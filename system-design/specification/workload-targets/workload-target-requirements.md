# Workload Target Requirements

A Workload Target MUST meet a baseline set of requirements to be considered Margo-conformant. These requirements ensure Margo-conformant workloads can be effectively managed on and/or hosted by a Workload Target. A Workload Target MUST be managed by only a single workload fleet manager. The WFM Client reports what each Workload Target can provide to the ecosystem through the Workload Target's [Profile](../margo-management-interface/profiles.md).

All Margo-conformant Workload Targets MUST provide the following components:

- A WFM Client

> Note: This is not required for a Workload Target behind a see-thru gateway. The gateway's WFM Client reports for the Workload Targets behind it.

All Workload Targets that host workloads MUST provide the following characteristics:

- At least one supported deployment technology
- At least one supported workload runtime
- An OTEL collector

> Note: See [Profile](../margo-management-interface/profiles.md) for the supported deployment technologies.

## Helm-enabled Workload Target Requirements

Workload Targets supporting the Helm deployment technology MUST provide the following additional components:

- Ability to deploy Helm charts
- Kubernetes orchestration platform

### Helm deployment approaches

Applications can be deployed as Helm charts using either Helm [version 3](https://helm.sh/docs/v3/topics/charts) or [version 4](https://helm.sh/docs/topics/charts) using Chart APIVersion v2 only.

Margo does not dictate how workloads packaged as Helm charts are deployed to a Workload Target. A compute supplier may choose a deployment approach that either interacts with the Kubernetes API (such as `helm install`) or an approach that renders the helm templates and applies the templates (such as `helm template` or Kustomization). In order to facilitate this choice, certain Helm functions are not supported. See the [Helm exceptions](../applications/application-description.md#helm-exceptions) for more details.

#### Probationary support for `.Capabilities.APIVersions.Has` function

**Feedback Wanted:** We are looking for feedback on supporting this function. If you are using a deployment method that does not support passing the list of Kubernetes APIs out of band, please let us know.

If a compute supplier chooses a deployment approach that does not interact with the Kubernetes API, the list of Kubernetes APIs available in the cluster MUST be provided out-of-band. This is supported by a variety of tooling such as the Helm Go SDK, `helm template` command, Kustomization, and ArgoCD.


## Compose-enabled Workload Target Requirements

Workload Targets supporting the Compose deployment technology MUST provide the following additional components:

- Ability to deploy Compose files
- An OCI container runtime, for example Docker or Podman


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

     




