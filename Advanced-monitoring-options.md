One may want not to check website with blackbox exporter.

Other options are:

## Rely on external metrics

This may be your cloud provider's LB metrics or external monitoring service.

For example, you may want to use service like [Pingdom](https://www.pingdom.com/) to check if website is available.

Then just scrape metrics from [pingdom-exporter](https://github.com/jusbrasil/pingdom-exporter).

This is how to achieve so:

1. Install exporter, check relevant exporter docs on how to do so.

2. Point pagetron to exporter and tune query:

    `values.yaml`

    ```
    query1m: |-
      label_replace(
        sum by (hostname) (
          pingdom_up == bool 1
        ),
        "instance", "$1", "hostname", "(.+)"
      )
    
    customMetricSources:
      - job_name: pingdom-exporter
        scheme: http
        metrics_path: /metrics
        static_configs:
          - targets:
              - pingdom-exporter:9158
    ```

For provider metrics, just use appropriate exporter and count e.g. "successful requests vs total requests count":

```
query1m: |-
  load_balancer.requests_count_per_second{code="[2-4].."}
  /
  load_balancer.requests_count_per_second{code=".+"}
  >= bool 0.999
```

## Self-host monitoring infrastructure

For example, you may host 3 `blackbox_exporters` in various regions and scrape all of them.

Then webside may be considered available in case 2/3 checks were successful.