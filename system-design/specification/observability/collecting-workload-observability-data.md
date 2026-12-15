# Collecting Workload Observability Data

For Workload Targets that host workloads there MUST be at least one OpenTelemetry collector deployed to collect the observability data required below. The compute supplier MAY choose to deploy multiple OpenTelemetry collectors with each collector receiving different parts of the observability data required below as long as all required observability data is collected.

The compute supplier MAY choose the deployment model they wish to follow but MUST follow these guidelines:

* The compute supplier MUST NOT use a deployment model requiring a deployment technology manifests to have foreknowledge of this deployment model (such as using manifest labels to support sidecar deployment).
* For multi-node capable Workload Targets the compute supplier MAY chose to deploy an OpenTelemetry collector on each node, or on only one or some of the nodes.
* For multi-node capable Workload Targets the compute supplier MUST ensure the communication between workloads and/or collector from one node to a collector on a different node is secure.

The compute supplier MUST NOT pre-configure exporters to send observability data from the Workload Target because the end user must control what observability data is exported.

The compute supplier MUST NOT attempt to inject auto-instrumentation (by using the [OpenTelemetry operator](https://github.com/open-telemetry/opentelemetry-operator#opentelemetry-auto-instrumentation-injection) for example) into any Margo-conformant workloads running on the Workload Target that are not owned by the compute supplier.

Compute suppliers are NOT required to provide backends for consuming observability data on the Workload Targets they supply.

> **Note:** See the [workload observability overview](../../overview/workload-observability.md) page for more information about workload observability.

## Container Platform Observability Requirements

In order to allow for monitoring the chosen container platform's state the compute supplier MUST ensure the following observability data is being collected and made available for export from the OpenTelemetry collector(s) on the Workload Target

### General

- The collector MUST receive data using the [OTLP](https://opentelemetry.io/docs/specs/otlp/) format.
  - It is recommended the compute supplier use the [OTLP Receiver](https://github.com/open-telemetry/opentelemetry-collector/blob/main/receiver/otlpreceiver/README.md) to allow workloads to send observability data to the collector.
  - If the compute supplier chooses not to use the OTLP Receiver they MUST provide the same functionality as the OTLP receiver.

> **Action:** We will need to determine if there is additional information the compute supplier needs to include as attributes for each message to ensure the source can be identified. For example, we may require a `workloadTargetId` attribute.

- Host observability data MUST be collected.
  - It is recommended the compute supplier use the [Host Metrics Receiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/receiver/hostmetricsreceiver/README.md) with the default configuration to collect this information but using this receiver is not required.
  - If the compute supplier chooses not to use the Host Metrics Receiver they MUST provided the same output as the Host Metrics Receiver's default configuration.

  > **Note:** Please see the [information below](#workload-observability-default-telemetry) for the default metrics emitted by the Host Metrics Receivers.

## Workload Fleet Management Client Observability Requirements

For several reasons, it is recommended the Workload Fleet Management Client be deployed as a containerized workload. If it is deployed this way, the workload's resource utilization observability data is captured automatically as part of the container platform observability requirements.

If the compute supplier chooses not to deploy the Workload Fleet Management Client as a containerized workload they MUST ensure the following resource usage observability data is available from the OpenTelemetry collector for their client.

> **Action:** Need to do research to determine if this makes sense, or not, when the client is not running as a containerized workload. We may have to leave it up to what is covered through device observability for this case. If it is possible, and makes sense, we need to define what should be provided.

In addition to the resource utilization data the Workload Fleet Management Client MUST also send the following minimum set of workload observability data to the open telemetry collector on the Workload Target. The compute supplier MAY choose to provided additional observability data if they wish.

> **Action:** We need to understand what the WOS/a is going to be doing to determine what this is.

### Connecting to the OpenTelemetry Collector

In order for a workload to publish its observability data to the collector on the Workload Target the compute supplier MUST inject the following environment variables into each container.

|Environment Variable|Description|
|---|---|
|GRPC_OTEL_EXPORTER_OTLP_ENDPOINT|(Optional) The URL for the workload to use to connect to the OpenTelemetry collector using gRPC.|
|HTTP_OTEL_EXPORTER_OTLP_ENDPOINT|(Required) The URL for the workload to use to connect to the OpenTelemetry collector HTTP + protobuf|
|OTEL_EXPORTER_OTLP_CERTIFICATE|(Optional)The PATH for the client certificate (in PEM format) to use for secure connections to the OpenTelemetry Collector. The workload must connect using the certificate if it is provided.|
|OTEL_EXPORTER_OTLP_PROTOCOL|(Optional) "grpc" if the preferred protocol is gRPC, "http/protobuf" if the preferred protocol is HTTP + protobuf. The default is "http/protobuf" if nothing is provided for this environment variable. If the preferred protocol is "grpc" but no gRPC endpoint is provided, or if the workload client cannot connect via gRPC, the workload client connects using "http/protobuf". |

> **Action:** We need to do some additional research to validate the above and see if any other data is needed for things like establishing a secure connection to the collector.

## Exporting Observability Data

End users MUST be able to export observability data from a Workload Target to collectors, or backends, onsite or in the cloud if they wish to make the information available to enable remote monitoring and diagnostics.

> **Decision Needed:** There is a dependency on the decisions about using OpenTelemetry instead of the management API approach. If OpenTelemetry is chosen then there would be some subset of data that MUST be exported to the workload fleet manager supplier.
>
> **Future Decision:**
> For MVS1 we have decided the configuration is updated manually. We know this is not ideal because it is error prone and can result in changes being made that should not be made. The current thinking is that the Device Fleet Management Client will be responsible for updating the configuration when the WOS vendor or customer needs to add exports but this is out of scope for MVS1.

OpenTelemetry allows using either a push or pull approach for getting data from a collector. Cloud based workload fleet management or observability platform service vendors should NOT require a pull method for collecting observability data because most end users will not allow Workload Targets to be exposed to the internet because of security concerns.

## Workload Observability Default Telemetry

The following telemetry data is collected by using the default configurations for the [Host Metrics Receiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/receiver/hostmetricsreceiver). You can find more information about the piece of telemetry from the receiver's documentation.

| Metric Group   |  Metric  |
|----------------|----------|
| CPU | Load Average (15m, 5m, 1m) |
| CPU | Time |
| Disk | IO |
| File System | Usage |
| Memory | Usage |
| Network | Connections |
| Network | Errors |
| Network | IO |
| Network | IO Packets |
| Network | IO Packets Dropped |
| Paging | Faults |
| Paging | Operations |
| Paging | Usage |
| Process | CPU Time |
| Process | Disk IO |
| Processes | Count |
| Processes | Created |

Each deployment technology specification may indicate additional default metrics that must be emitted for each deployment technology the workload target supports.
