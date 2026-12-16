# Add Pool-Based IP Allocation for Control Plane Endpoint

## Status

Provisional.

## Summary

This proposal introduces the ability to allocate IP addresses from
IP pools as the `host` value in
`Metal3Cluster.spec.controlPlaneEndpoint`.

It also introduces a mechanism to share cluster-level IP values
into per-machine metadata.

This allows fully automated VIP management for kube-vip deployments
without manual IP bookkeeping.

## Motivation

Currently:

- `Metal3Cluster.spec.controlPlaneEndpoint.host` must be a
  hardcoded IP. Operators must manually select a free IP, and
  manually track allocations.
- There is no mechanism to share cluster-level information
  (like the VIP) to individual machines.

### Goals

- Allow `controlPlaneEndpoint` to reference an IP pool,
  allocating one VIP per cluster.
- Allow `metaData` entries to read values from the
  `Metal3Cluster` object, so every machine receives the same
  cluster-level value.

## Proposal

### API Changes

#### 1. APIEndpoint Pool Reference (Metal3Cluster)

Add an optional pool reference field to `APIEndpoint`. It uses the
existing `IPPoolReference` type (`name`, `kind`, `apiGroup`)
instead of `FromPool`, whose required `key` field has no meaning
here:

```go
type APIEndpoint struct {
    Host     string           `json:"host,omitempty"`
    Port     int32            `json:"port,omitempty"`
    // NEW — pool reference for cluster-level VIP allocation
    FromPool *IPPoolReference `json:"fromPool,omitempty"`
}
```

**Semantics:**

- At least one of `host` or `fromPool` must be set (this can be
  done with a webhook). Once the controller has filled in `host`
  both are set, so `clusterctl move` and backup restores can
  re-create the object.
- `port` is always required regardless of how `host` is provided.
- When `fromPool` is set, the Metal3Cluster controller creates a
  CAPI `IPAddressClaim` and waits for allocation. Once fulfilled,
  `host` is populated with the allocated address. If `host` is
  already set, the controller does not create a new claim. After
  `clusterctl move` the existing `IPAddressClaim` moves with the
  Metal3Cluster through its owner reference.
- The `apiGroup` and `kind` on `fromPool` determine pool type.
  For CAPI-only allocation, set them to a CAPI-compatible pool.
  The controller always uses the CAPI `IPAddressClaim` path for
  this field (regardless of apiGroup/kind), since the allocation
  is per-cluster and doesn't go through the Metal3Data manager's
  per-machine claim flow.
- This is **per-cluster** allocation. One IP for the entire
  cluster lifetime.

**Example:**

```yaml
kind: Metal3Cluster
spec:
  controlPlaneEndpoint:
    fromPool:
      name: "vip-pool"
      apiGroup: "ipam.cluster.x-k8s.io"
      kind: "InClusterIPPool"
    port: 6443
```

#### 2. MetaDataFromCluster (Metal3DataTemplate)

Add a new metadata source type and field:

```go
type MetaDataFromCluster struct {
    Key   string `json:"key,omitempty"`
    // +kubebuilder:validation:Enum=controlPlaneHost;controlPlanePort
    Field string `json:"field,omitempty"`
}
```

Add to `MetaData`:

```go
type MetaData struct {
    // ... existing fields ...
    FromCluster []MetaDataFromCluster `json:"fromCluster,omitempty"` // NEW
}
```

**Semantics:**

- Reads a value from the `Metal3Cluster` associated with the
  machine's cluster.
- Every machine gets the **same** value.
- The `field` enum is restricted to `controlPlaneHost` and
  `controlPlanePort`.
- If the Metal3Cluster's `controlPlaneEndpoint.host` is empty
  (pool allocation pending), rendering fails with a retryable
  error.

**Example:**

```yaml
metaData:
  fromCluster:
  - key: "kube_vip_address"
    field: "controlPlaneHost"
  - key: "kube_vip_port"
    field: "controlPlanePort"
```

---

### Behavioral Changes

#### Metal3Data Controller (renderMetaData)

| Current Behavior                                                                                         | New Behavior                                                                                           |
| -------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| No access to Metal3Cluster during rendering                                                              | Fetches Metal3Cluster from `Cluster.spec.infrastructureRef` when `fromCluster` entries exist                                        |

#### Metal3Cluster Controller

| Current Behavior | New Behavior |
|------------------|--------------|
| `Create()` validates that `host` is non-empty | `Create()` validates that either `host` OR `fromPool` is set. If `fromPool` is set and `host` is empty, creates a CAPI `IPAddressClaim` and returns a transient error (requeue). |
| `IsValid()` requires `host != ""` | `IsValid()` accepts `host != ""` OR `fromPool != nil` |
| `Delete()` is a no-op | `Delete()` deletes the `IPAddressClaim` if one was created, releasing the IP back to the pool. |
| Cluster is marked ready immediately if endpoint is valid | Cluster is only marked ready once the IP is allocated and `host` is populated |

**IPAddressClaim lifecycle:**

- Name: `<metal3cluster-name>-controlplane-endpoint`
- Namespace: same as the Metal3Cluster
- OwnerReference: points to the Metal3Cluster (GC handles
  orphans)
- Labels: `cluster.x-k8s.io/cluster-name` for discoverability
- Spec.PoolRef: constructed from `fromPool.name`,
  `fromPool.kind`, `fromPool.apiGroup`
- Always uses the CAPI IPAddressClaim API
  (`ipam.cluster.x-k8s.io/v1beta2`), regardless of the pool's
  apiGroup/kind.

#### Webhook Validation

| Resource | New Validation |
|----------|---------------|
| Metal3Cluster | `controlPlaneEndpoint`: at least one of `host` or `fromPool` must be set on create. When `fromPool` is set, `host` may go from empty to set once, then `host` and `fromPool` are immutable |
| Metal3ClusterTemplate | Delegates to `IsValid()` |

---

### Interaction with Existing Features

#### Static controlPlaneEndpoint

Fully backward compatible. If `host` is set, the controller
behaves exactly as before. The `fromPool` field is optional and
defaults to nil.

---

## Alternatives Considered

### Using MetaDataString for cluster-value propagation

Rejected: overloads the `MetaDataString` struct with too many
mutually exclusive fields. The dedicated `fromCluster` field on
`MetaData` follows the existing pattern where each data source
gets its own top-level field.

### Supporting Metal3 IPClaim path for cluster VIP

Rejected: the cluster-level allocation is a single claim per
cluster, not per-machine. The Metal3 IPClaim path is tightly
coupled to the Metal3Data per-machine lifecycle (claim naming
uses `<data-name>-<pool>`, owner references point to
Metal3Data). Using CAPI `IPAddressClaim` directly with the
Metal3Cluster as owner is cleaner and forward-compatible. This
does not exclude Metal3 IPAM users: the `IPAddressClaim` CRDs are
installed by CAPI core, and the Metal3 IPAM controller also
fulfils CAPI `IPAddressClaim`s that reference an `IPPool`.

### Putting pool reference at top-level on Metal3ClusterSpec

Rejected: separates source and destination into sibling fields,
making the relationship implicit. Nesting inside `APIEndpoint`
is self-contained.

---

## Risks/Drawbacks

### Cluster Readiness Depends on IPAM

When using pool-based allocation, the Metal3Cluster cannot
become ready until the IPAM controller allocates an address. If
the IPAM controller is down or the pool is exhausted, the
cluster remains pending.

**Mitigation:** Transient errors with requeue. Automatic
recovery when IPAM becomes available. Users can always fall back
to static `host`.

### Ordering Dependency

`fromCluster` reads
`Metal3Cluster.Spec.ControlPlaneEndpoint.Host`. If the cluster
uses pool-based allocation, host is empty until allocation
completes. Machines created before the cluster is ready will
fail metadata rendering and requeue.

**Mitigation:** By design — CAPI doesn't create machines until
infrastructure is ready. The Metal3Cluster only reports ready
after the endpoint is populated.

### Metal3Cluster Discovery in renderMetaData

Finding the Metal3Cluster requires an extra lookup during
rendering.

**Mitigation:** Only performed when `fromCluster` entries exist.
The Metal3Cluster is read from `Cluster.spec.infrastructureRef`
in the same namespace, as the Metal3Machine controller already
does. This is deterministic and has no multiple-results case.

### APIEndpoint Spec Mutation

Writing back to `spec.controlPlaneEndpoint.host` from the
controller is unusual but consistent with the CAPI
infrastructure provider contract (providers populate the
endpoint on the infrastructure resource, CAPI copies it to
`Cluster.Spec`). It is enough to allow one update: once `host` is
set, it is treated as immutable. This immutability applies only
when `fromPool` is set; a user-provided `host` without `fromPool`
stays mutable as before. `fromPool` is immutable once `host` is
set.

---

## Implementation Plan

### Phase 1: Pool-Based Control Plane Endpoint

1. Add `FromPool *IPPoolReference` field to `APIEndpoint` in
   v1beta2, and `FromPool *corev1.TypedLocalObjectReference` in
   v1beta1 (v1beta1 has no `IPPoolReference`; it already uses
   `TypedLocalObjectReference` for pool references)
1. Update `IsValid()` to accept `fromPool != nil` as valid
   (even if host is empty)
1. Add CAPI `IPAddressClaim` creation in
   `ClusterManager.Create()` when `fromPool` is set
1. Add polling loop: on reconcile, check if the claim is
   fulfilled; if so, write the allocated IP to
   `spec.controlPlaneEndpoint.host`
1. Update `Delete()` to clean up the `IPAddressClaim`
1. Add webhook validation: at least one of `host` or `fromPool`
   on create; when `fromPool` is set, `host` may go from empty to
   set once, then `host` and `fromPool` are immutable
1. Update conversion functions

### Phase 2: Cluster Value Propagation

1. Add `MetaDataFromCluster` type and `fromCluster` field to
   `MetaData` in both v1beta2 and v1beta1 apis. The field must
   exist in v1beta1 as well, because `Metal3DataTemplate`
   conversion has no restore step and `metaData` is immutable. A
   v1beta1 read-modify-write would otherwise drop `fromCluster`
   and be rejected.
1. Add conversion functions between v1beta1 and v1beta2
1. Update `renderMetaData()` signature to accept
   `*Metal3Cluster`
1. Add helper to fetch Metal3Cluster from
   `Cluster.spec.infrastructureRef`
1. Resolve `fromCluster` entries during rendering
1. Only fetch Metal3Cluster when `fromCluster` entries exist

---

## References

- [Original issue](https://github.com/metal3-io/cluster-api-provider-metal3/issues/3498)
- [kube-vip deployment example](https://github.com/lentzi90/playground/blob/main/Metal3/cluster/kcp.yaml)
- [Metal3 IPAM migration tracking](https://github.com/metal3-io/cluster-api-provider-metal3/issues/2813)
