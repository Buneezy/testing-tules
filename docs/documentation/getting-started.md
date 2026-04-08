---
title: lol1
excerpt: >-
  This page will help you get started with repro-test. You'll be up and running
  in a jiffy!
hidden: true
link:
  url: https://dash.readme.com/
---
EP3 emits metrics that are exposed in the standard [Prometheus](https://prometheus.io/docs/introduction/overview/) format via `/metrics` endpoints. These metrics allow Platform Operators to monitor the state and behavior of EP3 components, helping them understand system performance, identify bottlenecks, detect failures early, and ensure production readiness.

## Viewing Metrics

EP3 supports Prometheus-compatible metric scraping. You can verify that metrics are being scraped correctly by checking the Prometheus 'targets' page, which shows all discovered services and their scrape status. Most users will scrape metrics into a Prometheus instance and view them via [Grafana](https://grafana.com/)  dashboards or custom queries.

### Default Metrics Endpoint

Each EP3 component exposes metrics at endpoints called `/metrics`.

EP3 components take advantage of the default `prometheus-community/prometheus` Helm Chart configuration. By adding standard annotations to the Kubernetes `Service` that targets the pod exposing `/metrics`, Prometheus will automatically discover and scrape it without any custom scrape configuration.

This means that if you want to keep things simple, you just need to use the `prometheus-community/prometheus` Helm Chart that supports scraping Kilkenny(and others) metrics out of the box. We recommend deploying the chart version `14.6.0`:

```
  - name: prometheus
    installed: true
    chart: prometheus-community/prometheus
    version: 27.31.0
    values:
      - prometheus.yaml
```

#### Example Config

For example, when you deploy Redpanda, it is configured by default to emit metrics but it is not configured for Prometheus to discover it. You can add annotations to the Redpanda Service for Prometheus to start scraping metrics from it. To add those annotations, just add this block to your Redpanda `values.yaml` file:

```yaml
service:
  internal:
    annotations:
      prometheus.io/scrape: "true"
      prometheus.io/port: "9644"
      prometheus.io/path: "/public_metrics"
```

After applying this change, you should be able to query redpanda metrics from Prometheus and from Grafana.

## EP3 Metrics

EP3 services use gRPC for internal communication, and the Prometheus client library can be configured to automatically emit gRPC-related metrics.

For example, `grpc_client_*` metrics track outgoing gRPC requests made by a service to other services. These metrics help monitor request volumes, error rates, and latencies for internal service-to-service communication.

In addition to these auto-generated metrics, EP3 services also expose custom application-level metrics that provide insight into domain-specific behaviors such as order flow, session state, and protocol-specific message handling.

<br />

<style>
  {`
                      /* CSS to ensure the table fits within the normal page width */
                      .wide-table-container {
                        /* Removed: overflow-x: auto */
                        /* Removed: margin-left: -20px; */
                        /* Removed: margin-right: -20px; */
                        /* Resetting any possible inherited issues */
                        width: 125%; 
                        padding: 0;
                        margin-right: 300px;
                      }

                      .custom-wide-table {
                        /* Set width to 100% to fit the parent container */
                        width: 120%; 
                        border-collapse: collapse; 
                        /* Setting table-layout to fixed helps ensure columns divide available space evenly */
                        table-layout: fixed; 
                      }

                      /* Basic styling for the table cells and headers */
                      .custom-wide-table th, 
                      .custom-wide-table td {
                        border: 1px solid #ccc;
                        padding: 10px;
                        text-align: left;
                        /* Use word-wrap to prevent wide content from causing horizontal overflow */
                        word-wrap: break-word; 
                      }

                      .custom-wide-table th {
                        background-color: #f2f2f2;
                      }
                      `}
</style>

<div className="wide-table-container">
  <table className="custom-wide-table">
    | Metric Name                                        | Type                | Description                                                                      | Services                                                                                                                                                                                   | Example Use Case                                                                              |
    | -------------------------------------------------- | ------------------- | -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :-------------------------------------------------------------------------------------------- |
    | matchingengine\_errors                             | Counter             | Count of requests resulting in errors                                            | matchingengine                                                                                                                                                                             | Track the health of the matching engine. Determine if there are a higher frequency of errors. |
    | matchingengine\_requests\_seconds\_bucket          | Histogram (buckets) | Histogram of request latencies (seconds)                                         | matchingengine                                                                                                                                                                             | Track performance of the system, specifically latency.                                        |
    | matchingengine\_requests\_seconds\_sum             | Histogram (sum)     | Sum of observed request durations (seconds)                                      | matchingengine                                                                                                                                                                             | Track performance of the system, specifically latency.                                        |
    | matchingengine\_requests\_seconds\_count           | Histogram (count)   | Count of observed request durations                                              | matchingengine                                                                                                                                                                             | Track performance of the system, specifically latency.                                        |
    | matchingengine\_book\_open\_order\_count           | Gauge               | Number of open orders per book                                                   | matchingengine                                                                                                                                                                             | Track liquidity across the platform.                                                          |
    | matchingengine\_book\_order\_latency\_microseconds | Gauge               | Latency from gateway to match engine in microseconds                             | matchingengine                                                                                                                                                                             | Track the health of the matching engine.                                                      |
    | tradesserver\_errors                               | Counter             | Count of events resulting in errors                                              | tradesserver                                                                                                                                                                               | Track the health of the system. Determine the error percentage of all requests.               |
    | tradesserver\_events\_seconds\_bucket              | histogram (buckets) | Histogram of event latencies (seconds)                                           | tradesserver                                                                                                                                                                               | Track performance of the system, specifically latency.                                        |
    | tradesserver\_events\_seconds\_sum                 | Histogram (sum)     | Sum of observed event durations (seconds)                                        | tradesserver                                                                                                                                                                               | Track performance of the system, specifically latency.                                        |
    | tradesserver\_events\_seconds\_count               | Histogram (count)   | Count of observed event durations                                                | tradesserver                                                                                                                                                                               | Determine latency of the Trades Server                                                        |
    | raise\_alert                                       | Gauge               | Unix timestamp of the most recent alert raised (one sample per unique label set) | alertserver                                                                                                                                                                                | Support for [Prometheus Alert Manager.](https://connamara-ep3.readme.io/docs/ep3-alerts#/)    |
    | grpc\_server\_started\_total                       | Counter             | Total number of RPCs started on the server                                       | admin-gateway, api-gateway, hedger, instruments, position, alertserver, basic-auth, firms, matchingengine, ordermanager, positionrisk, quotes, settlement, token, trades, banking, netting | Determine the load of the service (eg. requests/second)                                       |
    | grpc\_server\_handled\_total                       | Counter             | Total number of RPCs completed on the server, regardless of success or failure   | admin-gateway, api-gateway, hedger, instruments, position, alertserver, basic-auth, firms, matchingengine, ordermanager, positionrisk, quotes, settlement, token, trades, banking, netting | Determine the error rate, and error percentage per service.                                   |
    | grpc\_server\_msg\_received\_total                 | Counter             | Total number of RPC stream messages received on the server                       | admin-gateway, api-gateway, hedger, instruments, position, alertserver, basic-auth, firms, matchingengine, ordermanager, positionrisk, quotes, settlement, token, trades, banking, netting | Determine most requested service to determine if scaling the service will be beneficial       |
    | grpc\_server\_msg\_sent\_total                     | Counter             | Total number of gRPC stream messages sent by the server                          | admin-gateway, api-gateway, hedger, instruments, position, alertserver, basic-auth, firms, matchingengine, ordermanager, positionrisk, quotes, settlement, token, trades, banking, netting | Determine average stream size of messaged handled                                             |
    | grpc\_server\_handling\_seconds                    | Histogram           | Histogram of response latency (seconds) of gRPC handled by the server            | admin-gateway, api-gateway, hedger, instruments, position, alertserver, basic-auth, firms, matchingengine, ordermanager, positionrisk, quotes, settlement, token, trades, banking, netting | Determine percentage of slow unary queries per service                                        |
  </table>
</div>

## EP3 FIX Gateways Metrics

| Metric Name                         | Type                | Description                                               | Use Cases                                                                                     |
| ----------------------------------- | ------------------- | --------------------------------------------------------- | :-------------------------------------------------------------------------------------------- |
| grpc_client_handling_seconds_bucket | Histogram (buckets) | Histogram of gRPC client request latencies (seconds)      | Determine slow performing clients. Displays latencies for every client.                       |
| grpc_client_handling_seconds_sum    | Histogram (sum)     | Total sum of gRPC client request durations (seconds)      | Determine average handling time per client.                                                   |
| grpc_client_handling_seconds_count  | Histogram (count)   | Total number of gRPC client requests recorded for latency | Determine health of each client. Track percentage of slow or failed unary queries per client. |

## Dashboards

<br />

Default Grafana dashboards are provided for multiple EP3 services, including but not limited to the FIX gateways. These dashboards are deployed automatically into the cluster as ConfigMaps and include panels for:

* Session up/down status
* Message throughput (sent/received)
* Order and cancel activity
* Fill quantities and prices
* Reject/cancel-reject activity

## Disabling Metrics

Metrics are always exposed by default and cannot be disabled. If needed, you can prevent Prometheus from scraping a gateway by adjusting the Prometheus scrape config or using annotation rules.