# Install Prometheus & Grafana via Helm (kube-prometheus-stack)
# Prereq: kubectl context pointing to your EKS cluster

helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update

# Single chart including Prometheus, Grafana, node-exporter, etc.
helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring --create-namespace

# Get Grafana admin password
kubectl get secret -n monitoring monitoring-grafana -o jsonpath="{.data.admin-password}" | base64 -d; echo

# Port-forward to open Grafana locally
kubectl port-forward -n monitoring svc/monitoring-grafana 3001:80
# Open http://localhost:3001  (user: admin, pass: printed above)

# Your Node.js app exposes /metrics; Prometheus auto-discovers pods by annotations included in k8s/deployment.yaml.
