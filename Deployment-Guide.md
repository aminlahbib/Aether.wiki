# Deployment Guide

Complete guide for deploying Aether to production environments.

## Prerequisites

- AWS Account with appropriate permissions
- Terraform >= 1.5.0
- kubectl configured
- Helm 3.12.0+
- AWS CLI configured
- Docker (for building images)

## Infrastructure Setup

### 1. Configure AWS Credentials

```bash
aws configure
# Enter AWS Access Key ID
# Enter AWS Secret Access Key
# Enter default region (e.g., us-east-1)
# Enter default output format (json)
```

### 2. Initialize Terraform

```bash
cd infra/terraform

# Initialize Terraform
terraform init

# Review the plan
terraform plan

# Apply infrastructure
terraform apply
```

This will create:
- VPC with public/private subnets
- EKS cluster (`aether-prod-cluster`)
- RDS PostgreSQL instance
- NAT Gateways
- Security Groups

### 3. Configure kubectl

```bash
aws eks update-kubeconfig --name aether-prod-cluster --region us-east-1

# Verify connection
kubectl get nodes
```

## Building and Pushing Docker Images

### 1. Build Docker Image

```bash
cd services/ingestion-api

docker build -t aether/ingestion-api:latest .
```

### 2. Tag for Registry

```bash
docker tag aether/ingestion-api:latest \
  ghcr.io/your-org/aether-monorepo/ingestion-api:latest
```

### 3. Push to Registry

```bash
# Login to GitHub Container Registry
echo $GITHUB_TOKEN | docker login ghcr.io -u USERNAME --password-stdin

# Push image
docker push ghcr.io/your-org/aether-monorepo/ingestion-api:latest
```

## Kubernetes Deployment

### 1. Create Namespace

```bash
kubectl create namespace aether-prod
```

### 2. Create Secrets

```bash
kubectl create secret generic aether-secrets \
  --from-literal=neo4j-uri=bolt://neo4j-service:7687 \
  --from-literal=neo4j-user=neo4j \
  --from-literal=neo4j-password=your-secure-password \
  --from-literal=weaviate-url=http://weaviate-service:8080 \
  --from-literal=redis-url=redis://redis-service:6379/0 \
  -n aether-prod
```

### 3. Deploy with Helm

```bash
cd infra/k8s/aether-chart

helm upgrade --install aether-ingestion-api . \
  --namespace aether-prod \
  --set image.repository=ghcr.io/your-org/aether-monorepo/ingestion-api \
  --set image.tag=latest \
  --wait
```

### 4. Verify Deployment

```bash
# Check pods
kubectl get pods -n aether-prod

# Check services
kubectl get services -n aether-prod

# Check deployment status
kubectl rollout status deployment/aether-ingestion-api -n aether-prod
```

## Database Setup

### 1. Deploy Neo4j

```bash
# Using Helm chart (example)
helm repo add neo4j https://helm.neo4j.com/neo4j
helm install neo4j neo4j/neo4j \
  --namespace aether-prod \
  --set acceptLicenseAgreement=yes \
  --set neo4j.password=your-secure-password
```

### 2. Deploy Weaviate

```bash
# Using Helm chart (example)
helm repo add weaviate https://weaviate.github.io/weaviate-helm
helm install weaviate weaviate/weaviate \
  --namespace aether-prod
```

### 3. Deploy Redis

```bash
# Using Helm chart (example)
helm repo add bitnami https://charts.bitnami.com/bitnami
helm install redis bitnami/redis \
  --namespace aether-prod \
  --set auth.password=your-secure-password
```

### 4. Deploy Kafka

```bash
# Using Helm chart (example)
helm repo add confluentinc https://packages.confluent.io/helm
helm install kafka confluentinc/cp-helm-charts \
  --namespace aether-prod
```

## CI/CD Deployment

The project includes a GitHub Actions workflow for automated deployment.

### Workflow Steps

1. **Lint**: Python code linting with Ruff
2. **Build**: Docker image building
3. **Security Scan**: Trivy vulnerability scanning
4. **Deploy**: Helm deployment to EKS

### Triggering Deployment

Deployments are automatically triggered on push to `main` branch.

Manual trigger:
```bash
# Push to main branch
git push origin main
```

### Monitoring Deployment

Check GitHub Actions for deployment status:
- Repository → Actions → CI/CD Pipeline

## Environment Configuration

### Production Environment Variables

Set in Kubernetes secrets or Helm values:

```yaml
env:
  - name: NEO4J_URI
    valueFrom:
      secretKeyRef:
        name: aether-secrets
        key: neo4j-uri
  - name: WEAVIATE_URL
    valueFrom:
      secretKeyRef:
        name: aether-secrets
        key: weaviate-url
  - name: REDIS_URL
    valueFrom:
      secretKeyRef:
        name: aether-secrets
        key: redis-url
  - name: KAFKA_BOOTSTRAP_SERVERS
    value: "kafka:9092"
  - name: DEBUG
    value: "false"
```

## Scaling

### Horizontal Pod Autoscaling

Configured in Helm values:

```yaml
autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 10
  targetCPUUtilizationPercentage: 80
```

### Manual Scaling

```bash
kubectl scale deployment aether-ingestion-api \
  --replicas=5 \
  -n aether-prod
```

## Monitoring

### Health Checks

```bash
# Check pod health
kubectl get pods -n aether-prod

# Check service endpoints
kubectl get endpoints -n aether-prod

# Test health endpoint
kubectl port-forward svc/aether-ingestion-api 8000:8000 -n aether-prod
curl http://localhost:8000/health
```

### Logs

```bash
# View pod logs
kubectl logs -f deployment/aether-ingestion-api -n aether-prod

# View logs for specific pod
kubectl logs <pod-name> -n aether-prod
```

## Rollback

### Rollback Deployment

```bash
# View deployment history
kubectl rollout history deployment/aether-ingestion-api -n aether-prod

# Rollback to previous version
kubectl rollout undo deployment/aether-ingestion-api -n aether-prod

# Rollback to specific revision
kubectl rollout undo deployment/aether-ingestion-api \
  --to-revision=2 \
  -n aether-prod
```

### Rollback Helm Release

```bash
# View release history
helm history aether-ingestion-api -n aether-prod

# Rollback to previous version
helm rollback aether-ingestion-api -n aether-prod

# Rollback to specific revision
helm rollback aether-ingestion-api 2 -n aether-prod
```

## Troubleshooting

### Pod Not Starting

```bash
# Describe pod
kubectl describe pod <pod-name> -n aether-prod

# Check events
kubectl get events -n aether-prod --sort-by='.lastTimestamp'
```

### Service Not Accessible

```bash
# Check service
kubectl get svc -n aether-prod

# Check endpoints
kubectl get endpoints -n aether-prod

# Test connectivity
kubectl run -it --rm debug --image=busybox --restart=Never -- \
  wget -qO- http://aether-ingestion-api:8000/health
```

### Database Connection Issues

1. Verify database services are running
2. Check network policies
3. Verify connection strings in secrets
4. Test connectivity from pod

## Security Checklist

- [ ] All secrets stored in Kubernetes secrets or AWS Secrets Manager
- [ ] Network policies configured
- [ ] TLS/SSL enabled for external traffic
- [ ] Security scanning passed (Trivy)
- [ ] Least privilege IAM roles
- [ ] Regular security updates
- [ ] Backup strategy implemented
- [ ] Disaster recovery plan documented

## Backup and Recovery

### Database Backups

```bash
# Neo4j backup (example)
kubectl exec -it neo4j-pod -n aether-prod -- \
  neo4j-admin backup --backup-dir=/backups

# RDS automated backups (configured in Terraform)
# Backups are automatic with 7-day retention
```

### Restore from Backup

Document your restore procedures based on your backup strategy.

## Maintenance

### Updating Application

1. Build new Docker image
2. Push to registry
3. Update Helm values with new tag
4. Deploy: `helm upgrade ...`

### Updating Infrastructure

1. Update Terraform configuration
2. Review plan: `terraform plan`
3. Apply: `terraform apply`

---

**Related Pages**: [[Infrastructure]], [[Security]], [[Current-State]]

