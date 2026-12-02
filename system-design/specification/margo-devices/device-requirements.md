# Device Requirements

A device MUST meet a baseline set of requirements to be considered Margo-conformant. These requirements ensure devices can effectively manage Margo-conformant workload and/or host those workloads. A device MUST be managed by only a single workload fleet manager. A device reports what it can provide to the ecosystem through its [Profile](../margo-management-interface/profiles.md).

All Margo-conformant devices MUST provide the following components:

- A workload fleet management client

> Note: This is not required for a device behind a see-thru gateway.

All workload hosting devices MUST provide the following characteristics:

- At least one supported deployment technology
- At least one supported workload runtime
- An OTEL collector

See the deployment technology specification pertaining to the deployment technology the workload target supports for additional details on what is required by the workload target.

> Note: See [Profile](../margo-management-interface/profiles.md) for the supported deployment technologies.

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
