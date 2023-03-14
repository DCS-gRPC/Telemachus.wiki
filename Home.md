# Example Setup

This setup is an example that uses the Grafana cloud to collect, store and display metrics.

_Note that, even as an example guide, it is expected that readers are technologically savvy and able to explore new systems by themselves without relying on hand-holding as._

**Familiarity with the OpenTelemetry ecosystem is a big advantage.**

This guide will create the following system where data flows from DCS to the Grafana cloud:


```mermaid
graph TD;
    DCS-Dedicated-Server-->DCS-gRPC;
    DCS-gRPC-->Telemachus;
    Telemachus-->OpenTelemetry-Collector;
    OpenTelemetry-Collector-->Grafana-Cloud;
```

# Grafana Account

Go to https://grafana.com/ and register a free account. Grafana prides itself on having an (actually useful) free forever plan. The amount of Data collected by Telemachus can fit within these limits.

# Minimal OpenTelemetry Collector

Download the latest version from the [releases](https://github.com/open-telemetry/opentelemetry-collector-releases/releases) page. 

An example `OpenTelemetry Collector` config that connects the collector to the Grafana cloud is below. Make sure to replace the placeholder values with real values taken from your Grafana account Prometheus endpoint settings.

```yaml
receivers:
  otlp:
    protocols:
      grpc:

processors:
  batch:

exporters:
  logging:
  prometheusremotewrite:
    # For example: https://12345:afakagwuefygkufg@prometheus-prod-10-prod-us-central-0.grafana.net/api/prom/push
    endpoint: "https://YOUR_ACCOUNT_ID:YOUR_APP_TOKEN@THE_PUSH_URL"

service:
 pipelines:
   metrics:
     receivers: [otlp]
     processors: [batch]
     exporters: [prometheusremotewrite, logging]
```

Once you have configured the `OpenTelemetry Collector` then run it.

For a more in-depth configuration file that records OS level metrics and relies on the Contrib release of OpenTelemetry see [OpenTelemetry Advanced Config](https://github.com/DCS-gRPC/Telemachus/wiki/OtelCol-Advanced)

See this [guide](https://opentelemetry.io/docs/collector/) background information on getting started with the Open Telemetry ecosystem. 

# Telemachus

This guide assumes you are running `Telemachus` on the same server as the `OpenTelemetry Collector`. The `OpenTelemetry Collector` must be running for Telemachus to connect to it.

1. Download Telemachus from https://github.com/DCS-gRPC/Telemachus/releases and extract into a folder of your choice.
2. Modify the `configuration.yaml` file to suit your installation. The file
   has comments that explain the various options.
3. Run the bot using the `Telemachus.exe` or optionally run as a Windows Service
   (See below). For the initial runs we recommend not running as a service
   to make sure everything is setup correctly.

## Install as a windows service

Run the following command in a Powershell window with administrator
permissions, making sure to change the path to point to the correct location.

```
New-Service -Name Telemachus -BinaryPathName C:\YOUR\PATH\TO\Telemachus.exe -Description "Metrics application for DCS-gRPC" -DisplayName "Telemachus" -StartupType Automatic
```

# Startup

Make sure the `DCS Dedicated Server` is running, make sure that `DCS-gRPC` is installed and running and make sure that the `OpenTelemetry Collector` and `Telemachus` are running.

At this point metrics will be flowing into the Prometheus database in the Grafana Cloud.
