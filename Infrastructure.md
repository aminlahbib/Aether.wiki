# Infrastructure

Complete guide to Aether's infrastructure and Infrastructure as Code (IaC).

## Overview

Aether's infrastructure is fully defined as code using **Terraform** and deployed on **AWS**. The infrastructure follows best practices for security, scalability, and maintainability.

## Architecture

### AWS Resources

```
┌─────────────────────────────────────────────────┐
│                   AWS Cloud                      │
│                                                 │
│  ┌──────────────────────────────────────────┐  │
│  │              VPC (10.0.0.0/16)           │  │
│  │                                           │  │
│  │  ┌──────────────┐    ┌──────────────┐   │  │
│  │  │ Public Subnet│    │Public Subnet │   │  │
│  │  │  (AZ-1a)     │    │  (AZ-1b)     │   │  │
│  │  │              │    │              │   │  │
│  │  │  ┌────────┐  │    │  ┌────────┐  │   │  │
│  │  │  │ NAT GW │  │    │  │ NAT GW │  │   │  │
│  │  │  └────────┘  │    │  └────────┘  │   │  │
│  │  └──────────────┘    └──────────────┘   │  │
│  │                                           │  │
│  │  ┌──────────────┐    ┌──────────────┐   │  │
│  │  │Private Subnet│    │Private Subnet│   │  │
│  │  │  (AZ-1a)     │    │  (AZ-1b)     │   │  │
│  │  │              │    │              │   │  │
│  │  │  ┌────────┐  │    │  ┌────────┐  │   │  │
│  │  │  │  EKS   │  │    │  │  RDS   │  │   │  │
│  │  │  │ Nodes  │  │    │  │        │  │   │  │
│  │  │  └────────┘  │    │  └────────┘  │   │  │
│  │  └──────────────┘    └──────────────┘   │  │
│  │                                           │  │
│  └──────────────────────────────────────────┘  │
│                                                 │
└─────────────────────────────────────────────────┘
```

## Terraform Modules

### VPC Module

**Location**: `infra/terraform/modules/vpc/`

**Resources Created**:
- VPC with DNS support
- Public subnets (one per availability zone)
- Private subnets (one per availability zone)
- Internet Gateway
- NAT Gateways (one per availability zone)
- Route tables (public and private)
- Route table associations

**Configuration**:
```hcl
module "vpc" {
  source = "./modules/vpc"
  
  project_name     = "aether"
  environment      = "prod"
  vpc_cidr         = "10.0.0.0/16"
  availability_zones = ["us-east-1a", "us-east-1b", "us-east-1c"]
  
  tags = {
    Project     = "Aether"
    Environment = "Production"
    ManagedBy   = "Terraform"
  }
}
```

### EKS Module

**Location**: `infra/terraform/modules/eks/`

**Resources Created**:
- EKS Cluster (`aether-prod-cluster`)
- EKS Node Group
- IAM Roles (Cluster and Node Group)
- IAM Role Policy Attachments
- Security Groups

**Configuration**:
```hcl
module "eks" {
  source = "./modules/eks"
  
  cluster_name        = "aether-prod-cluster"
  vpc_id              = module.vpc.vpc_id
  private_subnet_ids  = module.vpc.private_subnet_ids
  public_subnet_ids   = module.vpc.public_subnet_ids
  
  node_group_instance_types = ["t3.medium"]
  node_group_desired_size   = 2
  node_group_min_size       = 1
  node_group_max_size       = 4
}
```

### RDS Module

**Location**: `infra/terraform/modules/rds/`

**Resources Created**:
- RDS Subnet Group
- RDS Security Group
- RDS PostgreSQL Instance
- Database backups configuration

**Configuration**:
```hcl
module "rds" {
  source = "./modules/rds"
  
  project_name    = "aether"
  environment     = "prod"
  vpc_id          = module.vpc.vpc_id
  subnet_ids      = module.vpc.private_subnet_ids
  
  db_instance_class = "db.t3.medium"
  db_allocated_storage = 20
  db_name         = "aetherdb"
  db_username     = "aether_admin"
  db_password     = var.rds_password  # From secrets
}
```

## Terraform State Management

### Backend Configuration

Terraform state is stored in **S3** with state locking via **DynamoDB**:

```hcl
terraform {
  backend "s3" {
    bucket = "aether-terraform-state"
    key    = "aether-prod/terraform.tfstate"
    region = "us-east-1"
  }
}
```

### State Locking

Prevents concurrent modifications using DynamoDB:
- Table: `terraform-state-lock`
- Region: `us-east-1`

## Kubernetes Infrastructure

### Helm Charts

**Location**: `infra/k8s/aether-chart/`

**Chart Structure**:
```
aether-chart/
├── Chart.yaml
├── values.yaml
└── templates/
    ├── deployment.yaml
    ├── service.yaml
    ├── ingress.yaml
    └── hpa.yaml
```

### Deployment Configuration

**Values** (`values.yaml`):
- Replica count: 2 (minimum)
- Auto-scaling: 2-10 replicas
- Resource limits: CPU 1000m, Memory 1Gi
- Health checks: Liveness and readiness probes

## Network Architecture

### VPC Configuration

- **CIDR Block**: 10.0.0.0/16
- **DNS Support**: Enabled
- **DNS Hostnames**: Enabled

### Subnet Strategy

**Public Subnets**:
- Purpose: Load balancers, NAT gateways
- Internet access: Direct via Internet Gateway
- CIDR: 10.0.0.0/24, 10.0.1.0/24, 10.0.2.0/24

**Private Subnets**:
- Purpose: Application workloads, databases
- Internet access: Via NAT Gateway
- CIDR: 10.0.10.0/24, 10.0.11.0/24, 10.0.12.0/24

### Security Groups

**Application Security Group**:
- Inbound: Port 8000 from ALB
- Outbound: All traffic

**Database Security Group**:
- Inbound: Port 5432 from application security group
- Outbound: None

**EKS Security Group**:
- Managed by EKS
- Allows cluster communication

## High Availability

### Multi-AZ Deployment

- **VPC**: Spans multiple availability zones
- **EKS**: Nodes distributed across AZs
- **RDS**: Multi-AZ enabled (production)
- **NAT Gateways**: One per AZ

### Auto-Scaling

**EKS Node Group**:
- Min: 1 node
- Desired: 2 nodes
- Max: 4 nodes

**Application Pods**:
- Min: 2 replicas
- Max: 10 replicas
- Target CPU: 80%

## Disaster Recovery

### Backup Strategy

**RDS**:
- Automated daily backups
- Retention: 7 days
- Multi-AZ for high availability

**Neo4j**:
- Manual backup procedures
- Backup to S3 (planned)

**Terraform State**:
- Stored in S3 with versioning
- Cross-region replication (planned)

### Recovery Procedures

1. **RTO**: 4 hours (Recovery Time Objective)
2. **RPO**: 24 hours (Recovery Point Objective)
3. **Failover**: Automated for RDS Multi-AZ

## Cost Optimization

### Resource Sizing

- **Development**: t3.medium instances
- **Production**: t3.large or larger (as needed)
- **RDS**: db.t3.medium (development), db.r5.large (production)

### Cost Monitoring

- Use AWS Cost Explorer
- Set up billing alerts
- Regular cost reviews

## Security

### Network Security

- Private subnets for databases
- Security groups with least privilege
- No direct internet access for databases

### Access Control

- IAM roles for EKS nodes
- Least privilege IAM policies
- Secrets in Kubernetes secrets or AWS Secrets Manager

### Encryption

- **At Rest**: RDS encryption enabled
- **In Transit**: TLS/SSL for all external traffic
- **Secrets**: Encrypted in Kubernetes secrets

## Monitoring and Logging

### CloudWatch

- Container logs
- Metrics collection
- Alarms (planned)

### Kubernetes Monitoring

- Pod health checks
- Resource usage metrics
- Event logging

## Terraform Commands

### Initialize

```bash
cd infra/terraform
terraform init
```

### Plan

```bash
terraform plan
```

### Apply

```bash
terraform apply
```

### Destroy

```bash
terraform destroy  # ⚠️ Use with caution
```

### Outputs

```bash
terraform output
```

## Variables

### Required Variables

- `rds_password`: RDS master password (sensitive)

### Optional Variables

See `variables.tf` for complete list with defaults.

## Best Practices

1. **Version Control**: All infrastructure code in Git
2. **State Management**: Remote state in S3
3. **Modularity**: Reusable Terraform modules
4. **Tagging**: Consistent resource tagging
5. **Documentation**: Inline documentation in code
6. **Testing**: Terraform plan before apply
7. **Review**: Code review for infrastructure changes

## Troubleshooting

### Terraform Issues

```bash
# Refresh state
terraform refresh

# Validate configuration
terraform validate

# Format code
terraform fmt
```

### EKS Issues

```bash
# Update kubeconfig
aws eks update-kubeconfig --name aether-prod-cluster

# Check cluster status
aws eks describe-cluster --name aether-prod-cluster
```

### Network Issues

```bash
# Check security groups
aws ec2 describe-security-groups

# Check route tables
aws ec2 describe-route-tables
```

---

**Related Pages**: [[Deployment-Guide]], [[Architecture]], [[Security]]

