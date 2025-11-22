# Frequently Asked Questions

Common questions and answers about Aether.

## General Questions

### What is Aether?

Aether is an Autonomous Corporate Nervous System - a B2B SaaS platform that provides real-time compliance monitoring, risk assessment, and intelligent governance for AI/ML models in enterprise environments.

### What problem does Aether solve?

Aether helps enterprises:
- Monitor AI/ML models for regulatory compliance
- Assess and manage risks in real-time
- Govern AI systems with confidence
- Protect sensitive data (PII)
- Maintain comprehensive audit trails

### Who is Aether for?

- Enterprise AI/ML teams
- Compliance officers
- Risk management professionals
- IT operations teams
- Executive leadership

## Technical Questions

### What technologies does Aether use?

See [[Home]] for the complete technology stack. Key technologies include:
- Python 3.11 + FastAPI (backend)
- Next.js 14 + React (frontend)
- Neo4j (graph database)
- Weaviate (vector database)
- Kafka (event streaming)
- Kubernetes (orchestration)
- AWS (cloud infrastructure)

### How does Neuro-Symbolic AI work?

Aether combines:
- **Symbolic AI (Neo4j)**: Rule-based reasoning and relationship modeling
- **Neural AI (Weaviate)**: Semantic search and pattern recognition

This hybrid approach enables both explicit compliance checking and intelligent pattern detection.

### Is Aether open source?

Currently, Aether is proprietary. Open source options may be considered in the future.

## Setup and Installation

### How do I get started?

See [[Getting-Started]] for a complete setup guide. Quick start:

```bash
git clone https://github.com/your-org/aether-monorepo.git
cd aether-monorepo
make up
```

### What are the system requirements?

- Docker 20.10+
- Docker Compose 2.0+
- Make
- 8GB+ RAM recommended
- 20GB+ disk space

### Can I run Aether locally?

Yes! Aether includes a complete Docker Compose setup for local development. See [[Getting-Started]].

## API Questions

### How do I use the API?

See [[API-Documentation]] for complete API reference. Quick example:

```bash
curl -X POST http://localhost:8000/ingest \
  -H "Content-Type: application/json" \
  -d '{
    "source": "my-app",
    "event_type": "user_action",
    "payload": {"user_id": "123", "action": "login"}
  }'
```

### Is authentication required?

Currently, authentication is not implemented (development only). Production deployments will require API keys or OAuth2 tokens.

### How does PII sanitization work?

Aether automatically detects and redacts PII (like email addresses) from ingested data. See [[API-Documentation]] for details.

## Deployment Questions

### How do I deploy to production?

See [[Deployment-Guide]] for complete deployment instructions. The process involves:
1. Setting up AWS infrastructure with Terraform
2. Building and pushing Docker images
3. Deploying to Kubernetes with Helm

### What cloud providers are supported?

Currently, AWS is fully supported. Azure and GCP support are planned.

### Can I deploy on-premises?

On-premises deployment is possible but requires manual Kubernetes setup. Cloud deployment is recommended.

## Security Questions

### How is data protected?

- PII sanitization
- Encryption at rest and in transit
- Network isolation
- Secrets management
- Regular security scanning

See [[Security]] for complete security documentation.

### Is Aether SOC 2 compliant?

SOC 2 compliance is planned but not yet achieved. Current security measures are in place.

### How are secrets managed?

- Development: Environment variables
- Production: Kubernetes secrets and AWS Secrets Manager

## Development Questions

### How do I contribute?

See [[Contributing]] for contribution guidelines. General process:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

### What coding standards are used?

- Python: PEP 8 with type hints
- TypeScript: Airbnb style guide
- Commit messages: Conventional Commits

See [[Development-Guide]] for details.

### How do I run tests?

```bash
# All tests
make test

# Backend only
cd services/ingestion-api && pytest

# Frontend only
cd services/web-dashboard && npm test
```

## Troubleshooting

### Services won't start

1. Check Docker is running: `docker ps`
2. Check logs: `make logs`
3. Verify ports are available
4. Check service health: `docker-compose ps`

### Database connection issues

1. Verify services are running
2. Check connection strings
3. Review service logs
4. Wait for health checks to pass

### Build failures

1. Clear caches: `make clean`
2. Rebuild: `make rebuild`
3. Check dependencies
4. Review error messages

## Roadmap Questions

### What features are coming?

See [[Current-State]] for the complete roadmap. Upcoming features include:
- Authentication and authorization
- Advanced compliance scoring
- Real-time alerting
- Mobile applications

### When will feature X be available?

Check [[Current-State]] for planned features and timelines. For specific requests, open a feature request issue.

## Support Questions

### Where can I get help?

- **Documentation**: Check the wiki and `/docs` directory
- **Issues**: Open a GitHub issue
- **FAQ**: This page
- **Email**: team@aether.example.com

### How do I report a bug?

1. Check if it's already reported
2. Create a new issue with:
   - Clear description
   - Steps to reproduce
   - Expected vs actual behavior
   - Environment details

### How do I request a feature?

1. Check existing issues and roadmap
2. Create a feature request issue
3. Describe the use case and benefits

---

**Related Pages**: [[Getting-Started]], [[Development-Guide]], [[Current-State]]

