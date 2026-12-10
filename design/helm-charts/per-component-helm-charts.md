<!--
 This work is licensed under a Creative Commons Attribution 3.0
 Unported License.

 http://creativecommons.org/licenses/by/3.0/legalcode
-->

# Per-component Helm charts

## Status

provisional

This proposal is a draft and has not been agreed.

Tracking issue: to be added. It must be linked here before this
proposal moves past `provisional`.

## Summary

Provide one Helm chart for each of Baremetal Operator (BMO), Ironic
Standalone Operator (IrSO), Cluster API Provider Metal3 (CAPM3) and IP
Address Manager (IPAM). Each
chart lives in the repository of the component it installs, carries the
same version as that component, and is published by the component's
existing release workflow. The charts are added next to the kustomize
configuration and clusterctl. They do not replace either.

In the BMO chart, values decide which cluster-scoped objects an
installation creates: one value for the CRDs and webhooks together, and
one value for each other kind. This lets one cluster hold several
installations of BMO, each with its own Ironic and its own watched
namespaces, while the CRDs and webhooks exist once.

This proposal replaces [single-pod-helm-chart](single-pod-helm-chart.md).

## Motivation

BMO and IrSO are installed with kustomize. CAPM3 and IPAM are installed
with clusterctl, the Cluster API Operator or kustomize. Users who deploy with
Helm, or with tools built on Helm, have to copy the `config/` directory
of each component and patch it.

Running more than one BMO in a cluster, for example one BMO and Ironic
per region, is possible today but manual. CRDs and webhook
configurations exist once per cluster, object names are fixed and
collide, and a namespace-scoped BMO needs a Role and RoleBinding written
by hand in every watched namespace, as described in the BMO
[namespace-scoped setup](https://github.com/metal3-io/baremetal-operator/blob/main/docs/namespace-scoped-setup.md)
document.

### Goals

- One chart per component, in the component's repository.
- Default values produce the same objects as the current kustomize
  configuration, apart from a short documented list of differences.
- In the BMO chart, values for the cluster-scoped objects, so the
  person installing chooses which installation creates which of them.
- Several BMO installations in one cluster, each with its own Ironic and
  a set of watched namespaces that no other installation watches.
- Chart version equal to the component release version, published by the
  existing release workflow.
- CI that detects when a chart and `config/` diverge, and that tests
  several BMO installations in one cluster.
- Charts are supported from the first release that contains them.

### Non-Goals

- A chart that installs all components together.
- Charts for ironic-image, Cluster API core, cert-manager or the MariaDB
  operator.
- Several installations of CAPM3, IPAM or IrSO in one cluster, or
  limiting any of them to some namespaces.
- Different versions of one component in one cluster.
- Replacing or deprecating the kustomize configuration, the release
  manifests or clusterctl.
- Changes to the component binaries.
- Publishing charts from `main`, or adding charts to existing release
  branches.

## Proposal

### Terminology

- **Installation**: one Helm release of one component chart.
- **Cluster-scoped object**: an object without a namespace, such as a
  CustomResourceDefinition, a webhook configuration, a ClusterRole, a
  ClusterRoleBinding or a Namespace.
- **Watched namespaces**: the namespaces a manager is configured to
  reconcile. An empty setting means all namespaces.

### Target topology

A cluster has one CAPM3 installation, one IPAM installation and one IrSO
installation, all watching all namespaces, and one or more BMO
installations. Each BMO
installation has its own release namespace, its own `Ironic` resource in
that namespace, and its own watched namespaces.

```text
capm3-system    CAPM3           watches all namespaces
ipam-system     IPAM            watches all namespaces
irso-system     IrSO            watches all namespaces
bmo-region-a    BMO + Ironic    watches tenant-a1, tenant-a2
bmo-region-b    BMO + Ironic    watches tenant-b1
tenant-a1       BareMetalHosts, Metal3Machines, IPPools, ...
tenant-a2       BareMetalHosts, Metal3Machines, IPPools, ...
tenant-b1       BareMetalHosts, Metal3Machines, IPPools, ...
```

The namespace names are examples.

CAPM3 does not create BareMetalHosts. It selects existing ones in the
namespace of the Metal3Machine. The namespace in which a workload
cluster is created therefore decides which BMO and which Ironic
provision its hosts. Two limits follow:

- All objects of a workload cluster are in one namespace, so one
  workload cluster cannot use hosts of two BMO installations.
- The watched namespaces of different BMO installations must not
  overlap. If they do, two managers reconcile the same host. The charts
  cannot detect this. It is the responsibility of the person installing.

All installations of one component in a cluster run the same version.

### User Stories

#### Story 1

As a user with one BMO, one IrSO, one CAPM3 and one IPAM, I install each with
`helm install` and default values and get the same objects that the
kustomize configuration gives me today, apart from the documented
differences.

#### Story 2

As an operator of several regions, I install BMO once per region in one
management cluster. Each installation has its own Ironic and watches
only the namespaces of its region. I create a workload cluster in a
region by creating it in one of that region's namespaces.

#### Story 3

As an operator who limits cluster-wide permissions, I let one BMO
installation create the CRDs and webhooks and install the others with no
cluster-scoped objects at all.

#### Story 4

As a release manager, I release a component as I do today and the chart
for that version is published without extra steps.

## Design Details

### Chart layout

Each repository gets a `chart/` directory that is the chart itself.
There is one chart per repository, and the chart name equals the
repository name.

```text
chart/
├── Chart.yaml
├── values.yaml
├── values.schema.json
├── files/        generated: CRDs, manager RBAC rules, webhook rules
├── templates/    hand-written
└── ci/           value files used by the CI jobs
```

`Chart.yaml` in git has a placeholder version. The release workflow sets
the real one, see [Versioning and release](#versioning-and-release).

As a follow-up after the first charts land, each chart gets a generated
`README.md` that documents every value: its type, default and allowed
values from `values.schema.json`, and its description from the comments
in `values.yaml`. A Makefile target regenerates it whenever `values.yaml`
or `values.schema.json` changes, and the generation check fails when the
committed file is out of date.

### Cluster-scoped objects

Only BMO can be installed several times and limited to some namespaces,
so only the BMO chart has values for its cluster-scoped objects. The
IrSO, CAPM3 and IPAM charts always create their CRDs, webhooks and
ClusterRole and always watch all namespaces.

In the BMO chart, CRDs and webhooks share one value and each other kind
of cluster-scoped object has its own. The value names in this document
are proposals and become fixed with the first released chart.

| Value | Objects | Default |
| ----- | ------- | ------- |
| `crdsAndWebhooks.enabled` | CRDs, webhook configurations, and the webhook Service, Certificate and manager port | `true` |
| `clusterRole.enabled` | Manager ClusterRole and ClusterRoleBinding | `true` |
| `metricsAuth.enabled` | ClusterRole and ClusterRoleBinding for `tokenreviews` and `subjectaccessreviews` | `true` |
| `namespaces.create` | A Namespace for each watched namespace | `false` |

The defaults match the current kustomize default. They include a
ClusterRole that lets the manager read and change Secrets in every
namespace. Installations that should not have that access set
`clusterRole.enabled: false`.

Rules for the BMO chart:

- CRDs and webhooks share one value. `BareMetalHost` and `HardwareData`
  are served in two versions, so their CRDs must point at a conversion
  webhook Service. Enabling them together guarantees that the Service
  exists.
- Exactly one BMO installation in a cluster has
  `crdsAndWebhooks.enabled: true`. Helm refuses a second one, because
  the CRDs already belong to another release.
- With `crdsAndWebhooks.enabled: false`, the manager runs with
  `--webhook-port=0`. Its objects are validated and converted by the
  installation that has the value on. This is correct because all
  installations run the same version.
- With `clusterRole.enabled: false`, the watched namespaces must be set
  and rendering fails if they are not. The chart then creates a Role and
  RoleBinding in each watched namespace and in the release namespace,
  from the same generated rule list as the ClusterRole.
- With `clusterRole.enabled: true` and watched namespaces set, the
  manager only reconciles those namespaces, but its permissions are
  still cluster-wide. Only `clusterRole.enabled: false` limits what the
  manager is able to access.
- With `metricsAuth.enabled: false`, the metrics endpoint cannot
  authenticate callers, so the chart turns the endpoint off.
- Namespaces created by the chart carry `helm.sh/resource-policy: keep`.
  Uninstalling must not delete every host in a namespace.

Rules for all charts:

- CRDs carry `helm.sh/resource-policy: keep`. Uninstalling must not
  delete every object of those kinds in the cluster.
- Object names start with the release name, where kustomize puts its
  name prefix today. BMO installations with different release names
  therefore do not collide. CRD names and the names of watched
  namespaces do not depend on the release name.
- The release namespace is created with `helm install
  --create-namespace`, not by the chart.

Helm has no default release name. The following release names and
namespaces give the same object names as kustomize. Taking over an
existing kustomize installation requires them.

| Chart | Release name | Namespace |
| ----- | ------------ | --------- |
| `baremetal-operator` | `baremetal-operator` | `baremetal-operator-system` |
| `ironic-standalone-operator` | `ironic-standalone-operator` | `ironic-standalone-operator-system` |
| `cluster-api-provider-metal3` | `capm3` | `capm3-system` |
| `ip-address-manager` | `ipam` | `metal3-ipam-system` |

### Watched namespaces

Only the BMO chart has watched namespaces. `watchNamespaces` is a list
and is passed to the manager as `WATCH_NAMESPACE`, comma-separated. An
empty list means all namespaces. The IrSO, CAPM3 and IPAM charts have no
such value.

When a cluster has more than one BMO installation, every one of them
sets `watchNamespaces`, including the installation that creates the
CRDs and webhooks. An empty list would overlap with all others.

Watched namespaces must exist before installation unless
`namespaces.create` is on. The person installing needs permission to
create Roles and RoleBindings in them.

Each BMO installation needs its own release namespace, because the
leader-election lease is per namespace.

A BMO installation with `clusterRole.enabled: false` cannot use the
alpha `HostClaims` feature, because that controller reads Namespace
objects, which a Role cannot grant for listing.

### The Ironic resource

Each BMO installation needs its own Ironic. The manager reads its Ironic
settings from the `ironic` ConfigMap. The BMO chart builds that
ConfigMap from two values, and can create the `Ironic` resource that
IrSO turns into a running Ironic.

- `ironic.name` (default `ironic`) names the `Ironic` resource in the
  release namespace that BMO takes its connection settings from. It
  becomes `IRONIC_NAME`. This default is what `config/use-irso` does
  today.
- `ironic.config` (default empty) is a map of further entries for the
  ConfigMap, as listed in the BMO
  [configuration](https://github.com/metal3-io/baremetal-operator/blob/main/docs/configuration.md)
  document. The chart does not check its keys. To use an Ironic endpoint
  instead of an `Ironic` resource, set `ironic.name` to an empty string
  and `ironic.config.IRONIC_ENDPOINT`.
- `ironic.create` (default `false`) renders one `Ironic` named
  `ironic.name` in the release namespace. `ironic.spec` is passed to
  the resource unchanged, so the BMO chart does not follow the `Ironic`
  API. IrSO validates it. Rendering fails if `ironic.name` is empty.

The release manifest is built from `config/default`, whose `ironic`
ConfigMap holds an unencrypted endpoint and addresses of a test
environment. The chart does not take these over as defaults. This is
one of the documented differences from the kustomize output.

`ironic.create: true` requires that the IrSO chart is installed first,
because it provides the `Ironic` CRD. An `Ironic` resource results in
pods on the host network with the `NET_ADMIN` and `NET_RAW`
capabilities. Whoever can set `ironic.spec` can therefore create such
pods.

Example values for one of several BMO installations. It creates no
cluster-scoped objects:

```yaml
crdsAndWebhooks:
  enabled: false
clusterRole:
  enabled: false
metricsAuth:
  enabled: false
watchNamespaces:
- tenant-a1
- tenant-a2
ironic:
  create: true
  # spec: passed to the Ironic resource unchanged
```

### Global values

Some settings mean the same in every chart. They are Helm `global`
values, which every chart reads and every chart's values schema accepts,
also where the chart does not use them. The charts are separate
releases, not subcharts of one chart, so a global value takes effect in
each installation that is given it. A cluster can keep one file with its
global values and pass it to every `helm install`.

| Value | Default | Meaning |
| ----- | ------- | ------- |
| `global.imageRegistry` | `quay.io/metal3-io` | Registry and path of the manager image |
| `global.podSecurityContext` | empty | Added to the security context of the manager pod |
| `global.securityContext` | empty | Added to the security context of the manager container |
| `global.clusterctl.move` | `false` | Labels CRDs for `clusterctl move`, see [Pivoting](#pivoting) |

The manager image is `<registry>/<image.name>:<image.tag>`. The registry
is `image.registry` of the chart if it is set, and
`global.imageRegistry` otherwise. `image.name` defaults to the image
name of the component and `image.tag` to the chart `appVersion` with a
leading `v`. A cluster that mirrors all Metal3 images sets only
`global.imageRegistry`. The global value does not change the images that
IrSO deploys for Ironic, which IrSO's own configuration sets.

### Security context

The security context of the manager pod and of the manager container is
built from three layers, each merged into the one before as Helm merges
maps:

1. The defaults of the chart, which are the settings of the kustomize
   configuration: the pod runs as non-root with the `RuntimeDefault`
   seccomp profile, and the container runs as user and group 65532,
   without privilege escalation and without capabilities.
1. `global.podSecurityContext` and `global.securityContext`.
1. `podSecurityContext` and `securityContext` of the chart.

A key set to `null` in a later layer is removed, and a list replaces the
list of an earlier layer. This lets clusters whose admission policies
require further settings, such as a read-only root filesystem, a
specific user ID or an `fsGroup`, set them once for all charts without
patching the rendered objects, and still differ for one chart:

```yaml
global:
  podSecurityContext:
    fsGroup: 65532
  securityContext:
    readOnlyRootFilesystem: true
```

The charts do not check the result. The API server and the admission
policies of the cluster do. The same values can also weaken the
defaults, for example by removing `runAsNonRoot`, so whoever sets the
values of an installation decides the security context of its manager.
The `Ironic` resource created by the BMO chart is not affected: IrSO
decides the security context of the Ironic pods.

### CAPM3, IPAM and Cluster API

CAPM3 is a Cluster API infrastructure provider and IPAM is a Cluster API
IPAM provider. Besides its own `IPClaim` kind, IPAM serves the
`IPAddressClaim` objects of Cluster API that refer to its `IPPool`. The
CAPM3 and IPAM charts are alternatives to clusterctl, not extensions of
it. The following applies to both.

- The chart sets the labels that the kustomize configuration sets: the
  provider label on all objects and the contract version labels on the
  CRDs.
- The chart does not create the inventory object that clusterctl uses to
  track providers. `clusterctl upgrade` does not manage a provider
  installed with Helm. A cluster uses either clusterctl or Helm for each
  of CAPM3 and IPAM, not both.
- Settings that clusterctl substitutes into the manifest as variables
  are chart values.
- Cluster API core and cert-manager must be present before IPAM is
  installed. Cluster API core, IPAM, cert-manager and the BMO CRDs must
  be present before CAPM3 is installed. They are not chart dependencies.

### Pivoting

`clusterctl move` only moves kinds whose CRD carries the
`clusterctl.cluster.x-k8s.io` label, or the
`clusterctl.cluster.x-k8s.io/move` or
`clusterctl.cluster.x-k8s.io/move-hierarchy` label. `clusterctl init`
adds the first label to the CRDs of CAPM3 and IPAM, so an installation
from a chart does not have it. BMO is not a Cluster API provider, so
`clusterctl` never labels its CRDs. The
[pivoting](../../docs/user-guide/src/capm3/pivoting.md) page tells users
to label them by hand, and the CAPM3 e2e tests label the `BareMetalHost`
and `HardwareData` CRDs. Without these labels, `clusterctl move` leaves
all objects of those kinds behind without an error.

`global.clusterctl.move: true` sets the labels at installation. Each
chart knows which of its CRDs need which labels, so the person
installing does not name labels or CRDs:

| Chart | CRDs | Labels |
| ----- | ---- | ------ |
| `baremetal-operator` | `BareMetalHost` | `clusterctl.cluster.x-k8s.io`, `clusterctl.cluster.x-k8s.io/move`, `clusterctl.cluster.x-k8s.io/move-hierarchy` |
| `baremetal-operator` | `HardwareData` | `clusterctl.cluster.x-k8s.io`, `clusterctl.cluster.x-k8s.io/move` |
| `cluster-api-provider-metal3` | all | `clusterctl.cluster.x-k8s.io` |
| `ip-address-manager` | all | `clusterctl.cluster.x-k8s.io` |
| `ironic-standalone-operator` | none | none |

All labels have an empty value. IrSO objects are not moved: the target
cluster gets its own IrSO and Ironic. In the BMO chart the value only
has an effect in the installation with `crdsAndWebhooks.enabled: true`,
which creates the CRDs.

### Source of truth

The kustomize configuration stays as it is and stays authoritative.

- `controller-gen` output (CRDs, manager role rules, webhook rules) is
  copied unchanged into `chart/files/` by the target that generates it
  today (`make manifests` in BMO and IrSO, `make generate` in CAPM3 and
IPAM).
- Each repository already has a CI check that fails when generation
  changes a file. In IrSO it is `git diff --exit-code`, which covers
  `chart/files/` as it is. In BMO (`hack/generate.sh`), CAPM3 and IPAM
  (`hack/codegen.sh`) it compares checksums of a fixed list of files,
  and `chart/files` is added to that list.
- Templates read those files with `.Files.Get`. File content is not
  parsed as a template, so braces in CRD descriptions are safe. The
  same rule list becomes a ClusterRole or a set of Roles.
- The generated CRDs have no conversion webhook and no cert-manager CA
  injection annotation. Kustomize adds both with patches, and both
  contain the Service, namespace and Certificate names of the
  installation. The CRD template therefore parses each file with
  `fromYaml`, adds the conversion webhook, the annotation and the
  labels, and writes the result with `toYaml`. The template lists the
  CRDs that get a conversion webhook: `BareMetalHost` and
  `HardwareData` in BMO, `Ironic` in IrSO, all CRDs in CAPM3 but
  `Metal3ClusterTemplate`, and all CRDs in IPAM. IPAM serves only
  `v1alpha1`, but its kustomize configuration adds the conversion webhook
  anyway, and the chart does the same. The
  comparison job below detects when this list and the kustomize patches
  differ.
- Everything else (Deployment, ServiceAccount, Services, Certificate,
  ConfigMaps, leader-election Role) is a hand-written template.
- A CI job renders the kustomize output that the release manifest is
  built from and `helm template` with the release name and namespace
  given in [Cluster-scoped objects](#cluster-scoped-objects), and
  compares the two object by object. Expected differences, such as Helm
  labels and the missing Namespace object, are listed in a file in the
  repository. Any other difference fails the job.
- For BMO, the comparison job uses a value file in `chart/ci/` that
  sets `ironic.name` and `ironic.config` to the content of
  `config/default/ironic.env`. For CAPM3 and IPAM, the kustomize output
  contains `clusterctl` variables, so the job applies their default
  values, in CAPM3 with the existing `hack/kustomize-sub.sh`.

### Versioning and release

- Chart `version` and `appVersion` equal the component release version
  without the leading `v`. Tag `v0.15.0` gives chart `0.15.0`, and tag
  `v0.15.0-rc.0` gives chart `0.15.0-rc.0`.
- There are no chart-only versions. A fix to a chart ships in the next
  patch release of the component.
- The chart is packaged once, from the tagged commit and after the
  image build, so that it pins the image by digest. The `release` job
  of the release workflow waits for the image build job and passes the
  digest to `make release`, which writes the chart package to `out/`
  with the other artifacts. CAPM3 and IPAM already build their release
  manifests this way. In BMO and IrSO the `release` job runs in parallel with the
  image build today, so their draft release will wait for the image.
- The package in `out/` is attached to the GitHub release. A following
  job pushes the same file as an OCI artifact to Quay under the
  `metal3-io` organization and signs it the same way as the image. The
  release asset and the OCI artifact are therefore identical.
- `hack/verify-release.sh` checks that the chart exists as a release
  asset and in the registry.
- Charts first ship in the next minor release of each component after
  they are merged. Existing release branches do not get a chart. New
  release branches carry the chart and its fixes like any other code.
- A released chart is supported. Its values follow the compatibility
  rule of the APIs: a value is not removed or renamed, and a default
  does not change meaning, without a deprecation period. Such changes
  use the `:warning:` PR prefix so they appear in the release notes.

The release order in [releasing.md](../../processes/releasing.md) does
not change. IPAM is already released before CAPM3, and IrSO before BMO.

### Implementation Details/Notes/Constraints

- Helm stores the chart and the rendered objects in a Secret limited to
  1 MiB. Stored twice, compressed and encoded, the CRDs take about 88
  KiB for BMO, 139 KiB for IrSO, 70 KiB for CAPM3 and 8 KiB for IPAM.
  CRDs in the chart templates are therefore not a size problem, and a
  separate CRD chart is not needed.
- Helm's `crds/` directory is not used. Helm cannot switch it off with a
  value and never upgrades the CRDs in it.
- Parsing the CRDs of all four components with `fromYaml` and writing
  them with `toYaml` was checked with Helm 4.3 and leaves their content
  unchanged.
- cert-manager is the only supported source of webhook certificates in
  the first version.
- BMO cannot serve webhooks without running controllers. The
  installation that has `crdsAndWebhooks.enabled: true` also reconciles
  its watched namespaces.

### Risks and Mitigations

- **Shared webhooks.** BMO webhooks use `failurePolicy: Fail`. While
  the installation that serves them is down, the following fails in
  every watched namespace of every installation: creating hosts,
  changing their spec or annotations, creating or updating objects of
  the other kinds that have a webhook, and requests that need
  conversion between API versions. This includes writes by the managers
  themselves. Status and finalizer updates of hosts are not affected.
  The BMO chart has a `replicas` value (default 1). BMO runs with leader
  election and every replica serves webhooks, so a second replica keeps
  them available while the first restarts. The user guide recommends
  two replicas for that installation. The first version has no value
  for a PodDisruptionBudget.
- **Removing the BMO installation that owns the CRDs.** The CRDs stay,
  but they then point at a conversion Service that no longer exists.
  Moving the CRDs to another installation means changing the Helm
  ownership metadata by hand. The user guide documents the procedure.
- **Chart and kustomize diverge.** Generated files are copied by the
  generation target and checked in CI. Hand-written templates are
  covered by the comparison job.
- **Overlapping watched namespaces.** Not detectable by a chart.
  Documented as a requirement.
- **Deleting a watched namespace.** BMO logs errors until the namespace,
  Role and RoleBinding exist again. This is existing behavior.
- **Values are a supported API from the first release.** Each chart has
  a `values.schema.json`, and the first version exposes only values
  that a test uses.
- **Cluster-wide Secret access.** Unchanged from today for default
  values. `clusterRole.enabled: false` limits it for BMO. IrSO, CAPM3
  and IPAM always have cluster-wide access.

### Work Items

In each of baremetal-operator, ironic-standalone-operator,
cluster-api-provider-metal3 and ip-address-manager:

1. Add `chart/` with templates, default values and a values schema.
1. Extend the generation target to copy generated files into
   `chart/files/`, and the generation check where it uses a file list.
1. Add the CI jobs of layers 1 and 2 of the [Test Plan](#test-plan).
1. Add a chart deployment variant to the existing system tests, layer 3.
1. Extend `make release`, the release workflow and
   `hack/verify-release.sh`, and update `docs/releasing.md`. In BMO and
   IrSO, make the `release` job wait for the image build.
1. Follow-up: generate the values documentation of the chart, with a
   Makefile target and the generation check, see
   [Chart layout](#chart-layout).

In baremetal-operator only:

1. Add the test with several installations.
1. Add the optional `Ironic` resource.

Outside these repositories:

1. Create the chart repositories in the Quay organization and decide
   their names.
1. Add a Helm deployment path to metal3-dev-env, so that the CAPM3 e2e
   tests in Jenkins can deploy BMO, IrSO, IPAM and CAPM3 with the charts.
1. Add the CI jobs to project-infra where they are required for merging.
1. In metal3-docs: add Helm installation to the BMO, IrSO, CAPM3 and
   IPAM installation pages, including the procedure for several BMO
   installations, state the chart support status in the version support
   page, and list the chart among the release artifacts.

### Dependencies

- Helm, at a version pinned with a checksum in CI.
- cert-manager in the target cluster.
- Chart repositories in the `metal3-io` Quay organization.
- metal3-dev-env, for the CAPM3 e2e tests.
- project-infra, for required jobs and the shared signing workflow.

No new Go dependencies and no changes to the binaries.

### Test Plan

Layers 1 and 2 run on every pull request that changes `chart/` or
`config/` and are required for merging.

Layer 1, static:

- `helm lint`.
- `helm template` with each value file in `chart/ci/`. Every chart has
  one for the defaults, and the same file with all global values, which
  every chart must accept. With that file the job checks the image
  registry, the CRD labels of [Pivoting](#pivoting), and that the
  security context merges defaults, global and chart values in that
  order, including a removed key. Every chart also has one where
  `image.registry` overrides `global.imageRegistry`. The CAPM3 and IPAM
  charts have one that sets the values that replace the `clusterctl`
  variables. BMO also has one with no cluster-scoped objects, watched
  namespaces, `namespaces.create: true` and `ironic.create: true`, one
  with an Ironic endpoint in `ironic.config`, and one with
  `replicas: 2`. The output is validated against the Kubernetes and
  CRD schemas.
- The comparison of kustomize and chart output.

The existing generation check covers `chart/files/`, see
[Source of truth](#source-of-truth).

Layer 2, installation in a kind cluster in GitHub Actions:

- Install with default values and wait until the manager is available.
- Check that a webhook rejects an invalid object.
- Upgrade from the previously released chart, once one exists.
- BMO: one installation with CRDs and webhooks and `replicas: 2`, and
  two installations without CRDs, webhooks, ClusterRole or metrics
  authentication, all three on separate watched namespaces, using the
  fixture provisioner. One of the two uses `namespaces.create: true`,
  the other uses namespaces that exist already. The test asserts that
  the two releases own no cluster-scoped objects other than those
  Namespaces and that each manager only reconciles hosts in its own
  namespaces.
- CAPM3: install cert-manager, Cluster API core, IPAM and the BMO CRDs
  first, then the chart. IPAM and the BMO CRDs are taken from the
  versions in the CAPM3 `go.mod`. IPAM is installed with its chart once
  a chart of that version is released, and from its release manifest
  until then. No BMO manager runs in this test.
- IPAM: install cert-manager and Cluster API core first, then the chart.

Layer 3, existing system tests deployed with the charts:

- IrSO functional tests, BMO e2e tests and IPAM e2e tests get a chart
  deployment variant that runs periodically and can be requested on a
  pull request. The IPAM variant sets `global.clusterctl.move`, which
  its pivoting test needs.
- CAPM3 e2e tests in Jenkins deploy BMO, IrSO, IPAM and CAPM3 with the
  charts through metal3-dev-env. This path passes
  `global.clusterctl.move: true` to all charts, which the pivoting
  tests need.

The comparison job needs care: it must normalize object order and
generated names without hiding real differences.

### Upgrade / Downgrade Strategy

- **From kustomize to a chart.** With the release name and namespace
  given in [Cluster-scoped objects](#cluster-scoped-objects), the chart
  produces the same object names. An existing installation can then be
  taken over by Helm after the Helm ownership labels and annotations
  are added to its objects. For BMO, `ironic.name` and `ironic.config`
  must be set to the content of the existing `ironic` ConfigMap. The
  user guide documents this. Nothing is taken over automatically.
- **Chart upgrades.** With several BMO installations, upgrade the one
  with `crdsAndWebhooks.enabled: true` first, then the others. For a
  short time older managers run against newer CRDs. This relies on the
  existing rule that served fields are not removed or renamed without
  deprecation.
- **Downgrades.** `helm rollback` of an installation without CRDs is
  possible within the same limits as today. Rolling back CRDs is not
  supported.

The upgrade from the previous chart is part of layer 2 of the test plan.

### Version Skew Strategy

- Chart and binary cannot differ, because the chart version is the
  component version.
- All installations of one component in a cluster run the same version,
  apart from the short time during an upgrade.
- Between components, the existing
  [version support](../../docs/user-guide/src/version_support.md)
  rules apply. The charts add no version constraints between each other.

## Drawbacks

- Every component gets a second description of how it is deployed, and
  a change to `config/` now often needs a matching change to the chart.
- The chart values become a supported interface with the first release,
  before they have been used widely.
- With several BMO installations, all of them depend on the one that
  serves the webhooks.
- Only BMO can be limited to some namespaces and to namespaced
  permissions. IrSO, CAPM3 and IPAM keep cluster-wide access.

## Alternatives

- **A separate chart repository**, as the replaced proposal suggested.
  Rejected because the chart contains generated CRDs and RBAC rules and
  must match one component version exactly.
- **One chart for all components.** Rejected because the components
  have separate release cycles and the charts live in separate
  repositories.
- **One value for all cluster-scoped objects.** Simpler, but it does not
  let an installation keep, for example, authenticated metrics while
  leaving out the CRDs.
- **Separate values for CRDs and webhooks.** Rejected because CRDs
  without a reachable conversion Service break access to the affected
  kinds in the whole cluster.
- **A separate CRD chart, or Helm's `crds/` directory.** Not needed for
  size, and `crds/` is never upgraded.
- **CRD files with the kustomize patches already applied.** The
  template would have to replace placeholder names as text. Parsing
  keeps `chart/files/` equal to the generator output.
- **A value for the name prefix, or the usual `fullnameOverride`.** Not
  needed, because the release name already is a prefix that the person
  installing chooses.
- **The Ironic settings of the release manifest as BMO chart
  defaults.** Rejected because they point at an unencrypted endpoint in
  a test environment.
- **Always setting the `clusterctl` labels on the CRDs.** Differs from
  the kustomize output and labels the CRDs for users who do not use
  `clusterctl move`.
- **A CRD label value in each chart**, a map of labels for all CRDs, or
  for BMO a map from CRD name to labels. The person installing would
  have to know which CRD needs which label, and would set the same
  intent separately in three charts.
- **Global values in an umbrella chart.** Helm passes global values to
  subcharts, but a chart that installs all components is a non-goal.
  Passing one file to each installation gives the same result.
- **A full image repository value.** A cluster that mirrors the Metal3
  images would set it in every chart. Splitting registry and name lets
  one global value cover all charts.
- **A fixed security context.** Admission policies differ between
  clusters, and a fixed security context would make users patch the
  rendered objects with a post-renderer.
- **A PodDisruptionBudget value, or `replicas` in the IrSO, CAPM3 and
  IPAM charts.** Left out of the first version. Only BMO has other
  installations that depend on its webhooks, and CAPM3 and IPAM are
  deployed without leader election today, so a second replica would
  need a further difference from the kustomize output.
- **Admission webhooks per installation with namespace selectors.**
  Gives each installation its own failure domain, but every installation
  then needs a cluster-scoped webhook configuration, and conversion is
  shared regardless.
- **A webhook-only BMO installation.** Needs a flag in the binary to
  turn controllers off. Possible later without changing the chart
  values.
- **The same values in the IrSO, CAPM3 and IPAM charts.** All are
  installed once and watch all namespaces, so turning their CRDs,
  webhooks or ClusterRole off only produces an installation that does
  not work.
- **Different versions per installation.** Requires CRDs to be released
  separately from the charts and one designated installation to serve
  conversion for all versions. Not needed for the target use.
- **Namespace scoping for IrSO, CAPM3 and IPAM.** All three binaries
  accept one watched namespace, but none of the projects ships or tests
  namespaced Roles, and the CAPM3 CRD migration needs cluster-scoped
  access to CRDs. It can be added later as new values without breaking existing
  ones.
- **The `Ironic` resource in the IrSO chart, or in no chart.** The BMO
  chart was chosen because BMO and Ironic are one-to-one.
- **A chart version separate from the component version.** Allows chart
  fixes without a component release, but needs its own tags and a
  compatibility table.
- **A chart revision as SemVer build metadata**, such as
  `0.15.0+chart.1`. Version comparison ignores build metadata, so tools
  do not see the revision as newer, and registries cannot store `+` in a
  tag.
- **IPAM in the CAPM3 chart.** IPAM has its own repository and release,
  and clusterctl installs it as a separate provider. A user of the
  Cluster API IPAM contract may also run IPAM without CAPM3.
- **A classic Helm repository.** Needs an index shared by four
  repositories or four repository URLs.
- **Generating the charts from the kustomize output**, or rendering the
  release manifests from the charts. The first cannot express the
  values for cluster-scoped objects well. The second changes the release
  artifacts and the clusterctl flow.
- **Experimental status for the first releases.** Would leave room to
  change values, at the cost of users not being able to rely on them.

## References

- [BMO namespace-scoped setup](https://github.com/metal3-io/baremetal-operator/blob/main/docs/namespace-scoped-setup.md)
- [Metal3 release process](../../processes/releasing.md)
- [Version support](../../docs/user-guide/src/version_support.md)
- [Replaced proposal: single-pod Helm chart](single-pod-helm-chart.md)
- [Pivoting](../../docs/user-guide/src/capm3/pivoting.md)
- [clusterctl provider contract](https://cluster-api.sigs.k8s.io/developer/providers/contracts/clusterctl)
- [Helm chart best practices for CRDs](https://helm.sh/docs/chart_best_practices/custom_resource_definitions/)
