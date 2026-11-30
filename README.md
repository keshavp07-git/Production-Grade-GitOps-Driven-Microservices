# Production-Grade GitOps-Driven Microservices

A production-oriented GitOps implementation of Google's [Online Boutique](https://github.com/GoogleCloudPlatform/microservices-demo) on AWS.

This project combines infrastructure automation, CI/CD, GitOps, observability, and Kubernetes autoscaling:

- **AWS EKS** for the Kubernetes platform
- **Terraform** for AWS infrastructure
- **GitHub Actions** for microservice builds and container publishing
- **Amazon ECR** and **GHCR** for container images
- **Argo CD** for continuous delivery
- **Argo CD Image Updater** for automated image rollouts
- **AWS Load Balancer Controller** and **Gateway API** for ingress
- **ExternalDNS** for DNS management
- **Prometheus**, **Alertmanager**, **Grafana**, **Elasticsearch**, **Filebeat**, and **Kibana** for observability
- **Horizontal Pod Autoscalers** for workload scaling

## Application Screenshot

![Alertmanager notifications delivered to Slack](docs/images/Screenshot%202026-11-30%20164227.png)

The deployment generates Prometheus alerts when workloads become unhealthy or exceed configured thresholds. Alertmanager routes the alerts to Slack and records them in the channel for investigation.

## Architecture

![Architecture](docs/images/Architecture01.png)

The project separates infrastructure and application delivery:

1. Terraform provisions the VPC, EKS cluster, IAM roles, bastion host, and supporting AWS resources.
2. GitHub Actions builds and tests microservice images.
3. Container images are pushed to a registry.
4. Argo CD continuously reconciles Kubernetes manifests with Git.
5. Argo CD Image Updater detects approved image updates and commits them to the Git repository.
6. Prometheus and Grafana monitor cluster and application health.
7. Alertmanager evaluates notifications and sends alerts to Slack.

## Online Boutique

Online Boutique is an e-commerce demo composed of eleven independent services communicating primarily over gRPC.

| Service | Language | Responsibility |
| --- | --- | --- |
| `frontend` | Go | User-facing web interface |
| `cartservice` | C# | Shopping cart backed by Redis |
| `productcatalogservice` | Go | Product catalog and search |
| `currencyservice` | Node.js | Currency conversion |
| `paymentservice` | Node.js | Mock payment processing |
| `shippingservice` | Go | Shipping cost estimation |
| `emailservice` | Python | Mock order-confirmation email |
| `checkoutservice` | Go | Checkout orchestration |
| `recommendationservice` | Python | Product recommendations |
| `adservice` | Java | Contextual advertisements |
| `loadgenerator` | Python/Locust | Synthetic user traffic |

## Repository Layout

```text
.
├── .github/workflows/       # CI workflows
├── argocd/                  # Argo CD and Image Updater configuration
├── docs/images/             # Architecture and implementation screenshots
├── external-dns/            # ExternalDNS Helm values
├── gateway-api-manifests/   # Gateway API resources
├── helm-chart/              # Shared Helm chart
├── istio-manifests/         # Istio configuration
├── kubernetes-manifests/    # Kubernetes deployment manifests
├── kustomize/               # Kustomize configuration
├── observability/           # Grafana, Prometheus, Kibana, and routing resources
├── scaling/                 # Horizontal Pod Autoscalers
├── src/                     # Microservice source code
└── terraform/               # AWS and EKS infrastructure
```

## Prerequisites

Install the following tools:

- AWS CLI
- Terraform
- kubectl
- Helm
- Git
- Docker

Configure an AWS IAM principal with permissions to create the required infrastructure:

```bash
aws configure
aws sts get-caller-identity
```

## Deploy the Infrastructure

From the repository root:

```bash
cd terraform
terraform init
terraform validate
terraform plan
terraform apply
```

After the apply completes, configure `kubectl` for the new cluster:

```bash
aws eks update-kubeconfig \
  --region <aws-region> \
  --name <eks-cluster-name>
```

Verify cluster access:

```bash
kubectl get nodes
kubectl get namespaces
```

## Configure the Bastion Host

The Terraform output provides the bastion host's public IP and private key location. Restrict SSH access to your public IP address before connecting.

```bash
ssh -i <private-key.pem> ubuntu@<bastion-public-ip>
```

The bastion host can be used to run administrative commands and access cluster resources without exposing the control plane publicly.

## Install Platform Components

Create the application and platform namespaces:

```bash
kubectl create namespace boutique-app
kubectl create namespace argocd
kubectl create namespace monitoring
kubectl create namespace kube-system
```

Install the AWS Load Balancer Controller, ExternalDNS, Argo CD, Prometheus, Grafana, and the logging stack using the values and manifests stored in this repository.

## Deploy with Argo CD

Install Argo CD:

```bash
kubectl apply -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Retrieve the initial administrator password:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 --decode
```

Port-forward the API server:

```bash
kubectl -n argocd port-forward svc/argocd-server 8080:443
```

Open `https://localhost:8080`, sign in as `admin`, and change the initial password.

Register the repository and create the application:

```bash
kubectl apply -f argocd/argocd-apps/boutique-app.yaml
```

Check application status:

```bash
kubectl -n argocd get applications
kubectl -n argocd get application boutique-app
```

## Image Updates

The CI workflows build and test changed microservices, then publish versioned container images.

Argo CD Image Updater monitors the configured image repositories and writes approved tag updates back to Git. Argo CD then reconciles the deployment automatically.

Commonly used files:

- `.github/workflows/microservice-ci.yaml`
- `argocd/image-updater.yaml`
- `argocd/argocd-apps/boutique-app.yaml`
- `helm-chart/values.yaml`

## Observability

Prometheus collects Kubernetes and application metrics. Grafana provides dashboards, Alertmanager evaluates alert rules and routes notifications, and Filebeat ships logs to Elasticsearch for analysis in Kibana.

Check monitoring workloads:

```bash
kubectl -n monitoring get pods
kubectl -n monitoring get svc
```

Useful resources:

- Prometheus: metrics collection and alert evaluation
- Alertmanager: alert grouping and notification routing
- Grafana: metrics dashboards
- Elasticsearch: log storage
- Kibana: log search and visualization
- Filebeat: Kubernetes log collection

## Autoscaling

Horizontal Pod Autoscalers scale workloads based on CPU utilization.

Apply the included autoscaling policies:

```bash
kubectl apply -f scaling/
```

Inspect scaling status:

```bash
kubectl -n boutique-app get hpa
kubectl -n boutique-app get pods
kubectl -n boutique-app top pods
```

The HPA configuration currently includes:

- `frontend`
- `cartservice`
- `checkoutservice`
- `recommendationservice`

## Verification

Run these checks after deployment:

```bash
kubectl get nodes
kubectl -n boutique-app get deployments
kubectl -n boutique-app get pods
kubectl -n boutique-app get svc
kubectl -n argocd get applications
kubectl -n monitoring get pods
```

Confirm that application pods are `Running`, Argo CD applications are `Synced` and `Healthy`, and monitoring services have endpoints available.

## Cleanup

Delete Kubernetes resources:

```bash
kubectl delete namespace boutique-app
kubectl delete namespace argocd
kubectl delete namespace monitoring
```

Destroy AWS infrastructure:

```bash
cd terraform
terraform destroy
```

Review the destroy plan carefully before confirming.

## Security Notes

- Never commit AWS access keys or private keys.
- Do not expose SSH or database ports to `0.0.0.0/0`.
- Store registry credentials and alert webhook URLs in Kubernetes Secrets or CI secrets.
- Rotate exposed credentials immediately.
- Review IAM policies and restrict them to the permissions required by each workload.
- Use a private container registry and image scanning where available.

## Contributing

Contributions are welcome. Use a focused branch, keep infrastructure and application changes reproducible, and test manifests or Terraform changes before submitting a pull request.
