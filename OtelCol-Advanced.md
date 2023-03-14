The following configuration will collect OS level metrics for Windows machines on a per-second basis. It **requires** the `contrib` version of the OpenTelemetry collector to be downloaded from the [releases page](https://github.com/open-telemetry/opentelemetry-collector-releases/releases) so make sure you get the correct version. For windows users this will be 
`otelcol-contrib_N.NN.N_windows_amd64.tar.gz`. You might need to press the "Show More Assets" button.

Replace `SERVER_SHORT_NAME` in the following config with a short identifier that identifies the server. If you do not want to do this and will only ever run one server then you can delete the `server_short_name: SERVER_SHORT_NAME` attribute lines.

```yaml
receivers:
  otlp:
    protocols:
      grpc:
  # https://github.com/influxdata/telegraf/tree/master/plugins/inputs/win_perf_counters contains a good list
  windowsperfcounters/processor:
    collection_interval: 1s
    metrics:
      processor.time:
        description: active and idle time of the processor
        unit: "%"
        gauge:
    perfcounters:
      - object: "Processor"
        instances: "*"
        counters:
          - name: "% Processor Time"
            metric: processor.time
            attributes:
              state: active
              server_short_name: SERVER_SHORT_NAME
          - name: "% Idle Time"
            metric: processor.time
            attributes:
              state: idle
              server_short_name: SERVER_SHORT_NAME

  windowsperfcounters/memory:
    collection_interval: 1s
    metrics:
      memory.bytes:
        description: the number of bytes in memory
        unit: bytes
        gauge:
    perfcounters:
      - object: "Memory"
        counters:
          - name: "Available Bytes"
            metric: memory.bytes
            attributes:
              state: available
              server_short_name: SERVER_SHORT_NAME
          - name: "Committed Bytes"
            metric: memory.bytes
            attributes:
              state: committed
              server_short_name: SERVER_SHORT_NAME

  windowsperfcounters/logicalDisk:
    collection_interval: 1s
    metrics:
      disk.time:
        description: Disk usage
        unit: "%"
        gauge:
      disk.queue.length:
        description: Disk queue length
        gauge:
    perfcounters:
      - object: "LogicalDisk"
        instances: "*"
        counters:
          - name: "% Idle Time"
            metric: disk.time
            attributes:
              state: idle
              server_short_name: SERVER_SHORT_NAME
          - name: "% Disk Time"
            metric: disk.time
            attributes:
              state: active
              server_short_name: SERVER_SHORT_NAME
          - name: "% Disk Read Time"
            metric: disk.time
            attributes:
              state: read
              server_short_name: SERVER_SHORT_NAME
          - name: "% Disk Write Time"
            metric: disk.time
            attributes:
              state: write
              server_short_name: SERVER_SHORT_NAME
          - name: "Current Disk Queue Length"
            metric: disk.queue.length
            attributes:
              server_short_name: SERVER_SHORT_NAME
              
  windowsperfcounters/physicalDisk:
    collection_interval: 1s
    metrics:
      disk.bytes:
        description: "Disk Bytes/sec"
        unit: "byes/sec"
        gauge:
    perfcounters:
      - object: "PhysicalDisk"
        instances: "*"
        counters:
          - name: "Disk Read Bytes/sec"
            metric: disk.bytes
            attributes:
              state: read
              server_short_name: SERVER_SHORT_NAME
          - name: "Disk Write Bytes/sec"
            metric: disk.bytes
            attributes:
              state: write
              server_short_name: SERVER_SHORT_NAME
              
  windowsperfcounters/network:
    collection_interval: 1s
    metrics:
      network.packets:
        description: "Network traffic Packets/second"
        unit: "packets/sec"
        gauge:
      network.bytes:
        description: "Network traffic Bytes/second"
        unit: "bytes/sec"
        gauge:
    perfcounters:
      - object: "Network Interface"
        instances: "*"
        counters:
          - name: "Packets Received/sec"
            metric: network.packets
            attributes:
              state: received
              server_short_name: SERVER_SHORT_NAME
          - name: "Packets Sent/sec"
            metric: network.packets
            attributes:
              state: sent
              server_short_name: SERVER_SHORT_NAME
          - name: "Bytes Received/sec"
            metric: network.bytes
            attributes:
              state: received
              server_short_name: SERVER_SHORT_NAME
          - name: "Bytes Sent/sec"
            metric: network.bytes
            attributes:
              state: sent
              server_short_name: SERVER_SHORT_NAME             
              
  # https://github.com/influxdata/telegraf/tree/master/plugins/inputs/win_perf_counters
  windowsperfcounters/process:
    collection_interval: 1s
    metrics:
      process.processor_time:
        description: Procss processor usage
        unit: "%"
        gauge:
      process.thread_count:
        description: Process thread count
        gauge:
      process.io_operations:
        description: IO operations per second.
        gauge:
      process.io_bytes:
        description: "Process IO Bytes/sec"
        unit: "byes/sec"
        gauge:
      process.pool_bytes:
        description: "Process paged/non-paged memory"
        unit: "byes"
        gauge:
      process.page_faults:
        description: "Page Faults"
        unit: "faults"
        gauge:
      process.handle_count:
        description: "Handle Count"
        unit: "handles"
        gauge:
      process.page_file_bytes:
        description: "Page File Bytes"
        unit: "bytes"
        gauge:
      process.page_file_bytes_peak:
        description: "Peak Page File Bytes"
        unit: "bytes"
        gauge:
    perfcounters:
      - object: "Process"
        instances: ["DCS", "SR-Server"]
        counters:
          - name: "% Processor Time"
            metric: process.processor_time
            attributes:
              server_short_name: SERVER_SHORT_NAME
          - name: "Thread Count"
            metric: process.thread_count
            attributes:
              server_short_name: SERVER_SHORT_NAME
          - name: "IO Write Operations/sec"
            metric: process.io_operations
            attributes:
              state: write
              server_short_name: SERVER_SHORT_NAME
          - name: "IO Read Operations/sec"
            metric: process.io_operations
            attributes:
              state: read
              server_short_name: SERVER_SHORT_NAME
          - name: "IO Write Bytes/sec"
            metric: process.io_bytes
            attributes:
              state: write
              server_short_name: SERVER_SHORT_NAME
          - name: "IO Read Bytes/sec"
            metric: process.io_bytes
            attributes:
              state: read
              server_short_name: SERVER_SHORT_NAME
          - name: "Pool Paged Bytes"
            metric: process.pool_bytes
            attributes:
              state: paged
              server_short_name: SERVER_SHORT_NAME
          - name: "Pool Nonpaged Bytes"
            metric: process.pool_bytes
            attributes:
              state: unpaged
              server_short_name: SERVER_SHORT_NAME
          - name: "Page Faults/sec"
            metric: process.page_faults
            attributes:
              server_short_name: SERVER_SHORT_NAME
          - name: "Handle Count"
            metric: process.handle_count
            attributes:
              server_short_name: SERVER_SHORT_NAME
          - name: "Page File Bytes"
            metric: process.page_file_bytes
            attributes:
              server_short_name: SERVER_SHORT_NAME
          - name: "Page File Bytes Peak"
            metric: process.page_file_bytes_peak
            attributes:
              server_short_name: SERVER_SHORT_NAME
exporters:
  logging:
  prometheusremotewrite:
    # For example: https://12345:afakagwuefygkufg@prometheus-prod-10-prod-us-central-0.grafana.net/api/prom/push
    endpoint: "https://YOUR_ACCOUND_ID:YOUR_APP_TOKEN@THE_PUSH_URL"

processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 1500
  batch:
    send_batch_size: 100
    timeout: 2s
    
service:
 pipelines:
   metrics:
     receivers: [otlp, windowsperfcounters/processor, windowsperfcounters/memory, windowsperfcounters/network, windowsperfcounters/logicalDisk, windowsperfcounters/physicalDisk, windowsperfcounters/process]
     processors: [memory_limiter, batch]
     exporters: [prometheusremotewrite, logging]
```