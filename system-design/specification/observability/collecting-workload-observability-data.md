# Collecting Workload Observability Data

For Workload Targets that host workloads there MUST be at least one OpenTelemetry collector deployed to collect the observability data required below. The compute supplier MAY choose to deploy multiple OpenTelemetry collectors with each collector receiving different parts of the observability data required below as long as all required observability data is collected.

The compute supplier MAY choose the deployment model they wish to follow but MUST use one of the following approaches.

![Deployment Model - Multi-Node Deployment](../../figures/System-design-observability-deployment1.drawio.svg)

For multi-node capable Workload Targets the compute supplier MAY chose to use the DaemonSet deployment model to ensure there is an OpenTelemetry collector running on each node.

![Deployment Model - DaemonSet](../../figures/System-design-observability-deployment2.drawio.svg)

For multi-node capable Workload Targets the compute supplier MUST ensure the communication between workloads, and collector, from one node to a collector on a different node is secure.

The compute supplier MUST NOT require the use of the sidecar deployment model at this time since this requires the pods/containers to have foreknowledge of this deployment model.

> **Action:** Some more research needs to be done here. If there is a way to do this dynamically without requiring the workload supplier to include special attributes on their pods then it may be allowed.

The compute supplier MUST NOT pre-configure exporters to send observability data from the Workload Target because the end user must control what observability data is exported.

The compute supplier MUST NOT attempt to inject auto-instrumentation (by using the [OpenTelemetry operator](https://github.com/open-telemetry/opentelemetry-operator#opentelemetry-auto-instrumentation-injection) for example) into any Margo-conformant workloads running on the Workload Target that are not owned by the compute supplier.

Compute suppliers are NOT required to provide backends for consuming observability data on the Workload Targets they supply.

> **Note:** See the [workload observability overview](../../overview/workload-observability.md) page for more information about workload observability.

## Container Platform Observability Requirements

In order to allow for monitoring the chosen container platform's state the compute supplier MUST ensure the following observability data is being collected and made available for export from the OpenTelemetry collector(s) on the Workload Target

### Kubernetes

For Workload Targets running Kubernetes the following is a minimum list of observability data that MUST be provided. The compute supplier MAY choose to provide additional observability data if they wish.

- Cluster (both single or multiple node) observability data MUST be collected.
  - It is recommended the compute supplier use the [Kubernetes Cluster Receiver](https://opentelemetry.io/docs/kubernetes/collector/components/#kubernetes-cluster-receiver) with the default configuration to collect this information but using this receiver is not required.
  - If the compute supplier chooses not to use the Kubernetes Cluster Receiver they MUST provide the same output as the Kubernetes Cluster Receiver's default configuration.

  > **Note:** Please see the [information below](#workload-observability-default-telemetry) for the default metrics emitted by the Kubernetes Cluster Receiver.

- Cluster events observability data MUST be collected.
  - It is recommended the compute supplier use either the [Kubernetes Objects Receiver](https://opentelemetry.io/docs/kubernetes/collector/components/#kubernetes-objects-receiver) or [Kubernetes Events Receiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/receiver/k8seventsreceiver/README.md) with the default configuration to collect this information but using either of these receivers is not required.
  - If the compute supplier chooses not to use either the Kubernetes Object Receiver or Kubernetes Events Receiver they MUST provide the same output as these Kubernetes Events Receiver's default configuration.

> **Action:** Need to determine which namespaces should be included. All of them, or just the ones the compute supplier is responsible for creating.
>
> **Action:** The Kubernetes objects receiver needs to be configured to export events and other resource logs so we'll need to document something additional for this receiver.

- Node, Pod and Container observability data MUST be collected.
  - It is recommended the compute supplier use the [Kubelet Stats Receiver](https://opentelemetry.io/docs/kubernetes/collector/components/#kubeletstats-receiver) with the default configuration to collect this information but using this receiver is not required.
  - If the compute supplier chooses not to use the Kubelet Stats Receiver they MUST provide the same output as the Kubelet Stats Receiver's default configuration.

  > **Note:** Please see the [information below](#workload-observability-default-telemetry) for the default metrics emitted by the Kubelet Stats Receiver.

- Metadata identifying the observability data's source MUST be added to the received observability data.
  - It is recommend the compute supplier use the [Kubernetes Attributes Processor](https://opentelemetry.io/docs/kubernetes/collector/components/#kubernetes-attributes-processor) with the default configuration to enhance the observability data with this additional metadata but using this processor is not required.
  - If the compute supplier chooses not to use the Kubernetes Attributes Processor they MUST provide the same metadata as the Kubernetes Attributes Processor's default configuration

  > **Note:** Please see the [information below](#workload-observability-default-telemetry) for the default attributes added by the Kubernetes Attributes Processor.

### Compose-based Workload Targets

For Workload Targets with runtimes supporting compose deployment technologies, such as Docker or Podman, the following is a minimum list of observability data that MUST be provided. The compute supplier MAY choose to provide additional observability data if they wish.

- Container observability data MUST be collected.
  - It is recommended the compute supplier use the [Docker Stats Receiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/receiver/dockerstatsreceiver/README.md) or [Podman Stats Receiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/receiver/podmanreceiver/README.md) with the default configuration to collect this information but using either of these receivers is not required.
  - If the compute supplier chooses not to use either receiver they MUST provide the same output as the receiver's default configuration.

  > **Note:** Please see the [information below](#workload-observability-default-telemetry) for the default metrics emitted by the Docker Stats and Podman Stats Receivers.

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

The following telemetry data is collected by using the default configurations for the receivers indicated above. You can find more information about each piece of telemetry from the receiver's documentation.

### Metrics

The following table shows the metrics emitted by the indicated receivers when using the default configuration.

| Metric Group   |  Metric  | Target | [Kubernetes Cluster Receiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/receiver/k8sclusterreceiver) |  [Kubelet Stats Receiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/receiver/kubeletstatsreceiver) | [Docker Stats Receiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/receiver/dockerstatsreceiver) | [Podman Stats Receiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/receiver/podmanreceiver) | [Host Metrics Receiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/receiver/hostmetricsreceiver) |
|----------|---------|-------|----------------|--------------------------|-------------------------|--------------------------|--------------------------|
| CPU | Limit | Container | X |  |  |  |  |
| CPU | Load Average (15m, 5m, 1m) | System |  |  |  |  | X |
| CPU | Time | Container, Kubernetes Node, Kubernetes Pod, System |  | X |  |  | X |
| CPU | Request | Container | X |  |  |  |  |
| CPU | Usage Kernel Mode | Container |   |  | X |  |  |
| CPU | Usage Per CPU | Container |  |  |  | X |  |
| CPU | Usage System | Container |  |  |  | X |  |
| CPU | Usage Total | Container |   |   | X | X |  |
| CPU | Usage Use Mode | Container |  |  | X |  |  |
| CPU | Utilization | Container, Kubernetes Node, Kubernetes Pod |  | X | X | X |   |
| Disk | IO | Container, System |  |  |  | X | X |
| Disk | IO Read | Container |  |  |  | X |  |
| Disk | IO Write | Container |  |  |  | X |  |
| Disk | IO Time | System |  |  |  | X |  |
| Disk | IO Time (Weighted) | System  |  |  |  | X |  |
| Disk | Operations | System |  |  |  | X |  |
| Disk | Operations Pending | System  |  |  |  | X |  |
| Disk | Operation Time | System |  |  |  | X |  |
| Disk | Total Read/Writes  |  System |  |  |  | X |  |
| File System | Available | Container, Kubernetes Node, Kubernetes Pod |  | X |  |  |  |
| File System | Capacity | Container, Kubernetes Node, Kubernetes Pod  |  | X |  |  |  |
| File System | Inodes | Kubernetes Volume, System |  | X |  | X |  |
| File System | Inodes Free | Volume |  | X |  |  |  |
| File System | Inodes Used | Volume |  | X |  |  |  |
| File System | Usage | Container, Kubernetes Node, Kubernetes Pod, System|  | X |  |  | X |
| Memory | Available | Container, Kubernetes Node, Kubernetes Pod  |  | X |  |  |  |
| Memory | File | Container |  |  | X |  |  |
| Memory | Limit | Container | X |  | X | X |  |
| Memory | Major Page Fault | Container, Kubernetes Node, Kubernetes Pod |  | X |  |  |  |
| Memory | Page Faults | Container, Kubernetes Node, Kubernetes Pod |  | X |  |  |  |
| Memory | Percent | Container |  |  | X | X |  |
| Memory | Request | Container | X |  |  |  |  |
| Memory | RSS | Container, Kubernetes Node, Kubernetes Pod |  | X |  |  |  |
| Memory | Total Cache | Container |  |  | X |  |  |
| Memory | Usage | Container, Kubernetes Node, Kubernetes Pod, System |  | X | X | X | X |
| Memory | Working Set | Container, Kubernetes Node, Kubernetes Pod |  | X |  |  |  |
| Network | Connections | System |  |  |  |  | X |
| Network | Errors | Kubernetes Node, Kubernetes Pod, System |  | X |  |  | X |
| Network | IO | Kubernetes Node, Kubernetes Pod, System |  | X |  |  | X |
| Network | IO Bytes Sent | Container |  |  | X | X |  |
| Network | IO Bytes Received | Container |  |  | X | X |  |
| Network | IO Packets | System |  |  |  |  | X |
| Network | IO Packets Dropped | System |  |  |  |  | X |
| Network | IO Packets Dropped (Incoming) | Container |  |  | X |  |  |
| Network | IO Packets Dropped (Outgoing) | Container |  |  | X |  |  |
| Paging | Faults | System |  |  |  |  | X |
| Paging | Operations | System |  |  |  |  | X |
| Paging | Usage | System |  |  |  |  | X |
| Process | CPU Time | System |  |  |  |  | X |
| Process | Disk IO | System |  |  |  |  | X |
| Process | Memory Usage | System |  |  |  |  X |  |
| Process | Memory Virtual | System |  |  |  | X |  |
| Processes | Count | System |  |  |  |  | X |
| Processes | Created | System |  |  |  |   | X |
| Resource Quota | Hard Limit | Various | X |  |  |  |  |
| Resource Quota | Used | Various | X |  |  |  |  |
| State | Ready | Container | X |  |  |  |  |
| State | Restarts | Container | X |  |  |  |  |
| State | Active Jobs | Cron Job | X |  |  |  |  |
| State | Current Scheduled Nodes | Daemonset | X |  |  |  |  |
| State | Desired Scheduled Nodes | Daemonset | X |  |  |  |  |
| State | Misscheduled Modes | Daemonset | X |  |  |  |  |
| State | Ready Nodes | Daemonset | X |  |  |  |  |
| State | Available | Deployment | X |  |  |  |  |
| State | Desired | Deployment | X |  |  |  |  |
| State | Current Replicas | HPA | X |  |  |  |  |
| State | Desired Replicas | HPA | X |  |  |  |  |
| State | Max Replicas | HPA | X |  |  |  |  |
| State | Min Replicas | HPA | X |  |  |  |  |
| State | Active Pods | Job | X |  |  |  |  |
| State | Desired Successful Pods | Job | X |  |  |  |  |
| State | Failed Pods | Job | X  |  |  |  |  |
| State | Max Parallel Jobs | Job | X |  |  |  |  |
| State | Successful Pods | Job | X |  |  |  |  |
| State | Phase | Namespace | X |  |  |  |  |
| State | Phase | Pod | X |  |  |  |  |
| State | Available | Replicaset | X |  |  |  |  |
| State | Desired | Replicaset | X |  |  |  |  |
| State | Available | Replication Controller | X |  |  |  |  |
| State | Desired | Replication Controller | X |  |  |  |  |
| State | Current Pods | Stateful Set | X |  |  |  |  |
| State | Desired Pods | Stateful Set | X |  |  |  |  |
| State | Ready Pods | Stateful Set | X |  |  |  |  |
| State | Updated Pods | Stateful Set | X |  |  |  |  |
| Storage | Available | Volume |  | X |  |  |  |
| Storage | Capacity | Volume |  | X |  |  |  |
| Storage | Limit | Container | X |  |  |  |  |
| Storage (Ephemeral) | Limit | Container | X |  |  |  |  |
| Storage | Requests | Container | X |  |  |  |  |
| Storage (Ephemeral) | Request | Container | X |  |  |  |  |

### Logs

The Kubernetes Events receiver collects the event logs when using the default configuration. The Kubernetes Object Receiver must be configured to collect the desired logs. Container logs must be emitted using OTLP.

### Kubernetes Attributes Processor

The following shows the attributes added to each signal when using the [Kubernetes Attribute Processors'](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor/k8sattributesprocessor) default configuration.

- k8s.namespace.name
- k8s.pod.name
- k8s.pod.uid
- k8s.pod.start_time
- k8s.deployment.name
- k8s.node.name
