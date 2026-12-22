# Workload Target Requirements

A Workload Target MUST meet a baseline set of requirements to be considered Margo-conformant. These requirements ensure Margo-conformant workloads can be effectively managed on and/or hosted by a Workload Target. A Workload Target MUST be managed by only a single workload fleet manager. The WFM Client reports what each Workload Target can provide to the ecosystem through the Workload Target's [Profile](../margo-management-interface/profiles.md).

All Margo-conformant Workload Targets MUST provide the following components:

- A WFM Client

> Note: This is not required for a Workload Target behind a see-thru gateway. The gateway's WFM Client reports for the Workload Targets behind it.

All Workload Targets that host workloads MUST provide the following characteristics:

- At least one supported [deployment technology](../../deployment-technology-specifications/registry.md)
- At least one supported workload runtime as defined by the applicable deployment technology specification
- An OTEL collector

## Device-sourced application parameters

The WFM Client MUST be able to resolve a `valueFrom.device.key` from the local install context of the selected Workload Target before an application is installed or updated. For a child target, including one selected autonomously by a gateway, the client MUST use that child's context, not the gateway's, an aggregate context, or another child's context. How the context is maintained or accessed locally is implementation-specific; it is not part of the Profile API and is not reported to the WFM.

Only explicitly exposed, non-secret configuration values are in scope. The Workload Target owner controls which keys are made available. Secret and credential references require a separate mechanism. A context change alone MUST NOT trigger redeployment; the client resolves the context again for each installation or update.

The provider MUST distinguish a missing key from an invalid value or a provider error. A missing key uses the fallback when present. If no fallback is present, deployment MUST fail when the source is required and the parameter MUST be omitted when it is optional. An invalid value, an unexpected type, or a provider error MUST cause a clearly reported deployment failure, even if a fallback exists or the source is optional. An explicitly supplied empty string is not a missing value. The client MUST NOT log resolved values.

The source contract for a key consists of its expected data type and any other validity rules defined for that key. The client MUST check device-supplied values against those rules. For example, `margo.cluster.hostname` has type `string`, so a numeric value is invalid and MUST cause deployment to fail rather than use a fallback. An empty string is a supplied value, not a missing key; its validity depends on the rules for that key. The standard keys and their types are listed below. This specification does not define a format-validation algorithm for those keys or a general mechanism for declaring vendor-defined key contracts.

Application Description configuration schemas are for UI generation and human input validation and MUST NOT be applied to device-supplied values. The WFM MUST NOT copy those schemas into Desired State for this purpose.

### Standard install-context keys

The following keys are optional; a Workload Target reports a key as missing if it does not supply a value. All keys below have type `string`.

| Key | Meaning |
|-----|---------|
| `margo.cluster.hostname` | FQDN used as the basis for externally reachable application URLs and certificate DNS names. |
| `margo.cluster.storageClass` | Kubernetes StorageClass for persistent volumes and claims. |
| `margo.cluster.ingressClass` | Recommended Kubernetes ingress class for applications. |
| `margo.device.dataPath` | Device-defined host path for application data, applicable only when the deployment technology supports host-path mounts. |

Example local context (illustrative, not a Profile payload):

```yaml
installContext:
  margo.cluster.hostname:
    type: string
    value: edge01.plant-a.example.com
  margo.cluster.ingressClass:
    type: string
    value: nginx
```

## Future Requirements

### Security Requirements

The following security requirements are not currently covered in the specification but expected to be covered in the future:

- Hardware-based security modules
- Secure boot
- Secure key storage and attestation mechanisms
- Zero trust security model

## Future Components

The following components are not currently required but are expected to be added in the future:

- A policy agent
- A device fleet management client
