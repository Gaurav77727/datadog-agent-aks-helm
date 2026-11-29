# Datadog Agent on AKS (Helm)

Reference configuration for deploying the **Datadog Agent** and **Cluster Agent** on an Azure Kubernetes Service (AKS) cluster with Helm, using environment-specific values files.

> Reference implementation built for learning and portfolio purposes. Review and adapt it before using it in a real environment.

## What is included

| File | Purpose |
|---|---|
| `values.yaml` | Base configuration: logs, APM, process collection, Cluster Agent, resource limits |
| `values-prod.yaml` | Production overrides (cluster name and tags) |
| `values-nonprod.yaml` | Non-production overrides (cluster name, tags, single Cluster Agent replica) |
| `.github/workflows/helm-validate.yml` | CI check that renders the chart with each values file |

## Design notes

- **No secrets in Git.** The API key is read from a Kubernetes Secret via `datadog.apiKeyExistingSecret`.
- **Environment separation.** One base file plus a small override file per environment.
- **Unified tagging.** `env` and `team` tags make it easy to filter dashboards and monitors.
- **Cluster Agent** runs with two replicas and a PodDisruptionBudget for resilience.

## Prerequisites

- An AKS cluster and `kubectl` access
- [Helm 3](https://helm.sh/docs/intro/install/)
- A Datadog account and API key

## Install

```bash
helm repo add datadog https://helm.datadoghq.com
helm repo update

kubectl create namespace datadog
kubectl create secret generic datadog-secret \
  --namespace datadog \
  --from-literal api-key="<YOUR_DATADOG_API_KEY>"

# Production
helm upgrade --install datadog-agent datadog/datadog \
  --namespace datadog -f values.yaml -f values-prod.yaml

# Non-production
helm upgrade --install datadog-agent datadog/datadog \
  --namespace datadog -f values.yaml -f values-nonprod.yaml
```

## Verify

```bash
kubectl get pods -n datadog
kubectl exec -n datadog ds/datadog-agent -c agent -- agent status
```

## Related

- [datadog-terraform-monitors](https://github.com/Gaurav77727/datadog-terraform-monitors): monitors as code with Terraform

## License

MIT
