# Supported release versions

The Cluster API Provider Metal3 (CAPM3) team maintains the two most recent minor
releases; older minor releases are immediately unsupported when a new
major/minor release is available. Test coverage will be maintained for all
supported minor releases and for one additional release for the current API
version in case we have to do an emergency patch release. For example, if v1.6
and v1.7 are currently supported, we will also maintain test coverage for
v1.5 for one additional release cycle. When v1.8 is released, tests for v1.5
will be removed.

Currently, in Metal³ organization only CAPM3 and IPAM follow CAPI release
cycles. The supported versions (excluding release candidates) for CAPM3 and
IPAM releases are as follows:

Cluster API Provider Metal3

| Minor release | API version | Status    |
| ------------- | ----------- | --------- |
| v1.15         | v1beta2     | Supported |
| v1.14         | v1beta2     | Supported |
| v1.13         | v1beta2     | Tested    |
| v1.12         | v1beta1     | EOL       |
| v1.11         | v1beta1     | EOL       |
| v1.10         | v1beta1     | EOL       |
| v1.9          | v1beta1     | EOL       |
| v1.8          | v1beta1     | EOL       |
| v1.7          | v1beta1     | EOL       |
| v1.6          | v1beta1     | EOL       |
| v1.5          | v1beta1     | EOL       |
| v1.4          | v1beta1     | EOL       |
| v1.3          | v1beta1     | EOL       |
| v1.2          | v1beta1     | EOL       |
| v1.1          | v1beta1     | EOL       |

IP Address Manager

| Minor release | API version | Status    |
| ------------- | ----------- | --------- |
| v1.15         | v1beta2     | Supported |
| v1.14         | v1beta2     | Supported |
| v1.13         | v1beta2     | Tested    |
| v1.12         | v1beta1     | EOL       |
| v1.11         | v1beta1     | EOL       |
| v1.10         | v1beta1     | EOL       |
| v1.9          | v1beta1     | EOL       |
| v1.8          | v1beta1     | EOL       |
| v1.7          | v1beta1     | EOL       |
| v1.6          | v1beta1     | EOL       |
| v1.5          | v1beta1     | EOL       |
| v1.4          | v1beta1     | EOL       |
| v1.3          | v1beta1     | EOL       |
| v1.2          | v1beta1     | EOL       |
| v1.1          | v1beta1     | EOL       |

The compatibility of IPAM and CAPM3 API versions with CAPI is discussed
[in the following docs](https://github.com/metal3-io/ip-address-manager#compatibility-with-cluster-api).

## Baremetal Operator

Since `capm3-v1.1.2`, BMO follows the semantic versioning scheme for its own
release cycle, the same way as CAPM3 and IPAM. Two branches are maintained as
supported releases. Following table summarizes BMO release/test process:

| Minor release | Status    |
| ------------- | --------- |
| v0.15         | Supported |
| v0.14         | Supported |
| v0.13         | Tested    |
| v0.12         | EOL       |
| v0.11         | EOL       |
| v0.10         | EOL       |
| v0.9          | EOL       |
| v0.8          | EOL       |
| v0.6          | EOL       |
| v0.5          | EOL       |
| v0.4          | EOL       |
| v0.3          | EOL       |
| v0.2          | EOL       |
| v0.1          | EOL       |

## Ironic-image

Since `v23.1.0`, Ironic follows the semantic versioning scheme for its own
release cycle, the same way as CAPM3 and IPAM. Three branches are maintained as
supported releases. Up to two older branches remain tested for compatibility
with supported Metal3 releases. Bug-fix backports depend on upstream Ironic
branch availability.

Following table summarizes Ironic-image release/test process:

| Minor release | Status    | Ironic Branch       |
| ------------- | --------- | ------------------- |
| v40.0         | Supported | bugfix/40.0         |
| v39.0         | Supported | stable/2026.2       |
| v38.0         | Supported | bugfix/38.0         |
| v37.0         | Tested    | bugfix/37.0         |
| v35.0         | Tested    | stable/2026.1       |
| v34.0         | EOL       | bugfix/34.0 (EOL)   |
| v33.0         | EOL       | bugfix/33.0 (EOL)   |
| v32.0         | EOL       | stable/2025.2       |
| v31.0         | EOL       | bugfix/31.0 (EOL)   |
| v30.0         | EOL       | bugfix/30.0 (EOL)   |
| v29.0         | EOL       | stable/2025.1       |
| v28.0         | EOL       | bugfix/28.0 (EOL)   |
| v27.0         | EOL       | bugfix/27.0 (EOL)   |
| v26.0         | EOL       | bugfix/26.0 (EOL)   |
| v25.0         | EOL       | bugfix/25.0 (EOL)   |
| v24.1         | EOL       | stable/2024.1 (EOL) |
| v24.0         | EOL       | bugfix/24.0 (EOL)   |
| v23.1         | EOL       | bugfix/23.1 (EOL)   |

## Ironic Standalone Operator

Ironic Standalone Operator (IrSO) follows the semantic versioning scheme for its
own release cycle, the same way as CAPM3 and IPAM. A major and minor version can
be supplied to the `Ironic` resource to request a specific branch of ironic-image
(and thus Ironic). Here are supported Ironic version values for each operator
release series (`x` represents patch versions):

| Operator release series | Ironic version(s)                    | Default version | Support status |
| ----------------------- | ------------------------------------ | --------------- | -------------- |
| latest (main)           | latest, 40.0, 39.0, 38.0             | latest          | Supported      |
| 0.13.x                  | 40.0, 39.0, 38.0                     | 40.0            | Supported      |
| 0.12.x                  | 39.0, 38.0, 37.0                     | 39.0            | Supported      |
| 0.11.x                  | 38.0, 37.0, 35.0                     | 38.0            | Tested         |
| 0.10.x                  | 37.0, 35.0, 34.0                     | 37.0            | Tested         |
| 0.9.x                   | 35.0, 34.0, 33.0                     | 35.0            | EOL            |
| 0.8.x                   | 34.0, 33.0, 32.0                     | 34.0            | EOL            |
| 0.7.x                   | 33.0, 32.0, 31.0                     | 33.0            | EOL            |
| 0.6.x                   | 32.0, 31.0, 30.0                     | 32.0            | EOL            |
| 0.5.x                   | 31.0, 30.0, 29.0, 28.0, 27.0         | 31.0            | EOL            |
| 0.4.x                   | 30.0, 29.0, 28.0, 27.0               | 30.0            | EOL            |
| 0.3.x                   | 29.0, 28.0, 27.0                     | latest          | EOL            |
| 0.2.x                   | 28.0, 27.0                           | latest          | EOL            |
| 0.1.x                   | 27.0                                 | latest          | EOL            |

IrSO 0.10.x remains Tested temporarily while existing downstream CI pins are
migrated to newer operator releases.

**NOTE:** the special version value `latest` always installs the latest
available version of ironic-image and Ironic. This version value is
supported by all releases of IrSO but only works reliably in the
latest release.

## Image tags

The Metal³ team provides container images for all the main projects and also
many auxiliary tools needed for tests or otherwise useful. Some of these images
are tagged in a way that makes it easy to identify what version of Cluster API
provider Metal³ they are tested with.

All container images are published through the
[Metal³ organization in Quay](https://quay.io/organization/metal3-io/).
Here are some examples:

- quay.io/metal3-io/cluster-api-provider-metal3:v1.15.0
- quay.io/metal3-io/baremetal-operator:v0.15.0
- quay.io/metal3-io/ip-address-manager:v1.15.0
- quay.io/metal3-io/ironic:v40.0.0
- quay.io/metal3-io/ironic-standalone-operator:v0.13.0

## CI Test Matrix

The table describes which branches/image-tags are tested in each periodic CI tests:

These combinations follow the CI job configuration and do not necessarily use
the latest component releases listed above.

<!-- markdownlint-disable MD013 -->

| INTEGRATION TESTS                                               | CAPM3 branch | IPAM branch  | BMO branch/tag | Keepalived tag | Ironic tag |
| --------------------------------------------------------------- | ------------ | ------------ | -------------- | -------------- | ---------- |
| metal3-periodic-ubuntu/centos-e2e-integration-test-main         | main         | main         | main           | latest         | latest     |
| metal3_periodic_main_integration_test_ubuntu/centos             | main         | main         | main           | latest         | latest     |
| metal3-periodic-ubuntu/centos-e2e-integration-test-release-1-15 | release-1.15 | release-1.15 | release-0.15   | latest         | v37.0.0    |
| metal3-periodic-ubuntu/centos-e2e-integration-test-release-1-14 | release-1.14 | release-1.14 | release-0.14   | latest         | v37.0.0    |
| metal3-periodic-ubuntu/centos-e2e-integration-test-release-1-13 | release-1.13 | release-1.13 | release-0.13   | latest         | v35.0.0    |

| FEATURE AND E2E TESTS                                            | CAPM3 branch | IPAM branch  | BMO branch/tag | Keepalived tag | Ironic tag |
| ---------------------------------------------------------------- | ------------ | ------------ | -------------- | -------------- | ---------- |
| metal3-periodic-centos-e2e-feature-test-main-pivoting            | main         | main         | main           | latest         | latest     |
| metal3-periodic-centos-e2e-feature-test-release-1-15-pivoting    | release-1.15 | release-1.15 | release-0.15   | latest         | v37.0.0    |
| metal3-periodic-centos-e2e-feature-test-release-1-14-pivoting    | release-1.14 | release-1.14 | release-0.14   | latest         | v37.0.0    |
| metal3-periodic-centos-e2e-feature-test-release-1-13-pivoting    | release-1.13 | release-1.13 | release-0.13   | latest         | v35.0.0    |
| metal3-periodic-centos-e2e-feature-test-main-remediation         | main         | main         | main           | latest         | latest     |
| metal3-periodic-centos-e2e-feature-test-release-1-15-remediation | release-1.15 | release-1.15 | release-0.15   | latest         | v37.0.0    |
| metal3-periodic-centos-e2e-feature-test-release-1-14-remediation | release-1.14 | release-1.14 | release-0.14   | latest         | v37.0.0    |
| metal3-periodic-centos-e2e-feature-test-release-1-13-remediation | release-1.13 | release-1.13 | release-0.13   | latest         | v35.0.0    |
| metal3-periodic-centos-e2e-feature-test-main-features            | main         | main         | main           | latest         | latest     |
| metal3-periodic-centos-e2e-feature-test-release-1-15-features    | release-1.15 | release-1.15 | release-0.15   | latest         | v37.0.0    |
| metal3-periodic-centos-e2e-feature-test-release-1-14-features    | release-1.14 | release-1.14 | release-0.14   | latest         | v37.0.0    |
| metal3-periodic-centos-e2e-feature-test-release-1-13-features    | release-1.13 | release-1.13 | release-0.13   | latest         | v35.0.0    |

| EPHEMERAL TESTS                                                | CAPM3 branch | IPAM branch | BMO branch/tag | Keepalived tag | Ironic tag |
| -------------------------------------------------------------- | ------------ | ----------- | -------------- | -------------- | ---------- |
| metal3_periodic_e2e_ephemeral_test_centos                      | main         | main        | main           | latest         | latest     |

<!-- markdownlint-enable MD013 -->

All tests use latest images of VBMC and sushy-tools.
