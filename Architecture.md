# Architecture

## System Architecture Overview

Aether employs a **cloud-native microservices architecture** designed for resilience, scalability, and maintainability. The system is built on a monorepo structure with clear service boundaries and well-defined interfaces.

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Client Layer                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ Web Dashboard│  │  Mobile App  │  │   API Users  │      │
│  │  (Next.js)   │  │   (Future)   │  │   (Future)   │      │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘      │
└─────────┼──────────────────┼──────────────────┼──────────────┘
          │                  │                  │
          └──────────────────┼──────────────────┘
                             │
┌────────────────────────────┼─────────────────────────────────┐
│                    API Gateway Layer                         │
│  ┌──────────────────────────────────────────────────────┐   │
│  │         Ingestion API (FastAPI)                      │   │
│  │  - /health  - /ingest  - /webhooks                   │   │
│  └────────────────────┬─────────────────────────────────┘   │
└───────────────────────┼──────────────────────────────────────┘
                        │
┌───────────────────────┼──────────────────────────────────────┐
│              Processing & Storage Layer                      │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐    │
│  │   Kafka  │  │  Neo4j   │  │ Weaviate │  │  Redis   │    │
│  │ (Events) │  │  (Graph) │  │ (Vector) │  │  (Cache) │    │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘    │
└──────────────────────────────────────────────────────────────┘
```

## Neuro-Symbolic AI Architecture

Aether's unique value proposition lies in its **Neuro-Symbolic AI** approach, combining two complementary AI paradigms:

### 1. Symbolic AI (Neo4j Graph Database)

**Purpose**: Knowledge representation, reasoning, and relationship modeling

**Capabilities**:
- Compliance rule enforcement
- Audit trail tracking
- Model dependency graphs
- Regulatory requirement mapping
- Relationship-based reasoning

**Example Graph Structure**:
```cypher
(Model)-[:HAS_RISK]->(Risk:High)
(Model)-[:COMPLIES_WITH]->(Regulation:GDPR)
(Model)-[:DEPENDS_ON]->(Data:CustomerData)
(Data)-[:CONTAINS]->(PII:Email)
```

### 2. Neural AI (Weaviate Vector Database)

**Purpose**: Semantic search, similarity matching, and pattern recognition

**Capabilities**:
- Similar compliance issue detection
- Anomaly detection in model behavior
- Semantic search across audit logs
- Risk pattern matching
- Embedding-based similarity

**Example Vector Embeddings**:
- Model descriptions → Vector embeddings
- Compliance violations → Vector embeddings
- Risk patterns → Vector embeddings

## Microservices Architecture

### Service: Ingestion API

**Technology**: Python 3.11 + FastAPI

**Responsibilities**:
- Receive data from external sources
- Sanitize PII (email redaction)
- Validate incoming data (Pydantic)
- Route events to Kafka
- Store metadata in Neo4j
- Cache frequently accessed data in Redis

**Key Endpoints**:
- `GET /health` - Health check
- `POST /ingest` - Data ingestion endpoint

**Data Flow**:
```
External Source → Ingestion API → PII Sanitization → Kafka → Processing
                                    ↓
                                 Neo4j (Metadata)
                                    ↓
                                 Redis (Cache)
```

### Service: Web Dashboard

**Technology**: Next.js 14 (App Router) + React 18 + TypeScript

**Responsibilities**:
- User interface for compliance monitoring
- Real-time dashboard updates
- Model risk visualization
- Compliance score display
- Interactive data exploration

**Features**:
- Dark mode UI
- Real-time KPI cards
- Model risk table
- Responsive design

## Data Storage Strategy

### Neo4j (Graph Database)

**Version**: Neo4j 5 Enterprise

**Schema Design**:
- **Nodes**: Event, Model, Risk, Regulation, Data, PII
- **Relationships**: HAS_RISK, COMPLIES_WITH, DEPENDS_ON, CONTAINS, TRIGGERED

**Use Cases**:
- Model dependency tracking
- Compliance rule graph
- Audit trail relationships
- Risk propagation analysis

**Configuration**:
- License: Evaluation (development) / Commercial (production)
- Plugins: APOC (Awesome Procedures on Cypher)
- Ports: 7474 (HTTP), 7687 (Bolt)

### Weaviate (Vector Database)

**Version**: Weaviate 1.24.0

**Schema Design**:
- **Classes**: ModelDescription, ComplianceViolation, RiskPattern
- **Properties**: text, embeddings, metadata

**Use Cases**:
- Semantic search across models
- Similar violation detection
- Pattern matching in audit logs

**Configuration**:
- Modules: text2vec-openai, text2vec-cohere, text2vec-huggingface
- Port: 8080

### Redis (Cache)

**Version**: Redis 7 Alpine

**Data Structures**:
- **Strings**: API response cache
- **Hashes**: User session data
- **Sorted Sets**: Real-time metrics

**TTL Strategy**:
- API responses: 5 minutes
- Session data: 30 minutes
- Metrics: 1 hour

**Configuration**:
- Port: 6379
- Password protected
- AOF (Append Only File) persistence

### Kafka (Event Streaming)

**Version**: Apache Kafka 7.5.0 (Confluent Platform)

**Topics**:
- `aether.ingestion.events` - Raw ingestion events
- `aether.compliance.checks` - Compliance validation events
- `aether.risk.alerts` - Risk alert events

**Partitioning Strategy**: By source system

**Configuration**:
- Zookeeper: Required for coordination
- Port: 9092 (external), 29092 (internal)
- Auto-create topics: Enabled

### PostgreSQL (RDS)

**Version**: PostgreSQL 14

**Use Cases**:
- Relational data storage
- Transactional data
- User management
- Configuration storage

**Configuration**:
- Instance: db.t3.medium (development)
- Storage: 20GB (development)
- Multi-AZ: Enabled (production)
- Encryption: At-rest encryption

## Infrastructure Architecture

### AWS Infrastructure (Terraform)

#### VPC Module
- **Public Subnets**: Load balancers, NAT gateways
- **Private Subnets**: EKS nodes, RDS, internal services
- **NAT Gateways**: Outbound internet access for private resources
- **Internet Gateway**: Public internet access
- **Availability Zones**: Multi-AZ for high availability

#### EKS Module
- **Cluster**: `aether-prod-cluster`
- **Node Groups**: Auto-scaling worker nodes
- **Networking**: VPC CNI, service mesh ready
- **Version**: Kubernetes 1.28

#### RDS Module
- **Engine**: PostgreSQL 14
- **Deployment**: Single-AZ (development) / Multi-AZ (production)
- **Backup**: 7-day retention
- **Encryption**: At-rest encryption enabled

### Kubernetes Deployment (Helm)

**Helm Chart Structure**:
```
aether-chart/
├── values.yaml      # Configuration
├── Chart.yaml       # Chart metadata
└── templates/       # K8s manifests
    ├── deployment.yaml
    ├── service.yaml
    └── ingress.yaml
```

**Deployment Strategy**:
- **Replicas**: 2 (minimum)
- **Auto-scaling**: HPA (2-10 replicas)
- **Resource Limits**: CPU 1000m, Memory 1Gi
- **Health Checks**: Liveness and readiness probes

## Security Architecture

### PII Sanitization

**Process**:
1. Receive data payload
2. Recursively traverse data structure
3. Apply regex patterns for PII detection
4. Replace matches with `[REDACTED]`
5. Store sanitized version

**Supported PII Types**:
- Email addresses (currently implemented)
- Extensible for SSN, phone numbers, etc.

### Secrets Management

- **Kubernetes Secrets**: Application credentials
- **AWS Secrets Manager**: Database passwords (production)
- **Environment Variables**: Development/local

### Network Security

- **Private Subnets**: Database and internal services
- **Security Groups**: Least privilege access
- **TLS/SSL**: All external communications encrypted

## Scalability Considerations

### Horizontal Scaling

- **API Service**: Stateless, scales horizontally
- **Kafka**: Partition-based parallelism
- **Neo4j**: Read replicas for query scaling
- **Weaviate**: Sharding for large datasets

### Caching Strategy

- **API Response Cache**: Redis (5min TTL)
- **Database Query Cache**: Application-level caching
- **CDN**: Static assets (future)

### Performance Optimization

- **Connection Pooling**: Neo4j, Redis, PostgreSQL
- **Async Processing**: Kafka consumers
- **Batch Operations**: Bulk inserts to databases

## Monitoring & Observability

### Metrics (Future)

- **Prometheus**: Metrics collection
- **Grafana**: Visualization dashboards
- **Custom Metrics**: API latency, error rates, throughput

### Logging

- **Structured Logging**: JSON format
- **Log Aggregation**: CloudWatch / ELK Stack
- **Log Levels**: INFO, WARNING, ERROR

### Tracing (Future)

- **Distributed Tracing**: OpenTelemetry
- **Service Mesh**: Istio / Linkerd

## Disaster Recovery

### Backup Strategy

- **Neo4j**: Daily backups to S3
- **RDS**: Automated daily backups (7-day retention)
- **Weaviate**: Snapshot-based backups
- **Kafka**: Replication factor 3

### Recovery Procedures

1. **RTO**: 4 hours (Recovery Time Objective)
2. **RPO**: 24 hours (Recovery Point Objective)
3. **Failover**: Automated failover for RDS Multi-AZ

---

**Related Pages**: [[Project-Overview]], [[Infrastructure]], [[Security]]

