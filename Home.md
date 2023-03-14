# Example Setup

This setup is an example that uses the Grafana cloud to collect, store and display metrics. Note that, even as an example guide, it is expected that readers are technologically savvy and able to explore new systems by themselves without relying on hand-holding.

# Grafana setup

Go to https://grafana.com/ and register a free account. Grafana prides itself on having an (actually useful) free forever plan. The amount of Data collected by Telemachus can fit within these limits.

# Minimal OpenTelemetry Collector

See this [guide](https://opentelemetry.io/docs/collector/) for getting started with the Open Telemetry collector. An example OpenTelemetry Collector that connects to the Grafana cloud is below. Make sure to replace the placeholder values with real values taken from your Grafana account Prometheus endpoint settings.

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