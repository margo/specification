# Workload Target Requirements

A Workload Target MUST meet a baseline set of requirements to be considered Margo-conformant. These requirements ensure Margo-conformant workloads can be effectively managed on and/or hosted by a Workload Target. A Workload Target MUST be managed by only a single workload fleet manager. The WFM Client reports what each Workload Target can provide to the ecosystem through the Workload Target's [Profile](../margo-management-interface/profiles.md).

All Margo-conformant Workload Targets MUST provide the following components:

- A WFM Client

> Note: This is not required for a Workload Target behind a see-thru gateway. The gateway's WFM Client reports for the Workload Targets behind it.

All Workload Targets that host workloads MUST provide the following characteristics:

- At least one supported [deployment technology](../../deployment-technology-specifications/registry.md)
- At least one supported workload runtime as defined by the applicable deployment technology specification
- An OTEL collector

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
