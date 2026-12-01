# Monitoring: Prometheus and Grafana

The API exposes Prometheus metrics at `/metrics` (request counts by method, endpoint and status,
and a request-latency histogram). This folder adds the monitoring stack and a dashboard.

- `servicemonitor.yaml`: tells Prometheus to scrape the API's `/metrics` endpoint every 30 seconds
- `learningsteps-dashboard.json`: Grafana dashboard with request volume, requests by status, p95 latency,
  a database-health proxy, pods scraped and CPU per pod

## Install

The stack is `kube-prometheus-stack` (Helm). Alertmanager is disabled to save resources on a two-node
lab cluster. The Grafana password is generated at install time and never stored in a file.

    helm upgrade --install prometheus kube-prometheus-stack \
      --repo https://prometheus-community.github.io/helm-charts \
      --namespace monitoring --create-namespace \
      --set prometheus.prometheusSpec.serviceMonitorSelectorNilUsesHelmValues=false \
      --set prometheus.prometheusSpec.retention=2d \
      --set alertmanager.enabled=false \
      --set grafana.adminPassword=<random password>
    kubectl apply -f monitoring/servicemonitor.yaml

Grafana is not exposed publicly. Reach it with a port-forward, then import the dashboard JSON:

    kubectl port-forward -n monitoring svc/prometheus-grafana 3000:80

## Notes

- The ServiceMonitor is needed: the Prometheus Operator does not read `prometheus.io/*` annotations.
- The app has no dedicated database metric. The "database health proxy" panel shows the share of 5xx
  responses; database-backed endpoints fail with 5xx when PostgreSQL is unreachable.
- Prometheus renames a scraped label called `endpoint` to `exported_endpoint`, so the dashboard
  queries avoid that label.
