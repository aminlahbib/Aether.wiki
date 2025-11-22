# Getting Started

This guide will help you get Aether up and running on your local machine for development and testing.

## Prerequisites

Before you begin, ensure you have the following installed:

### Required Software

- **Docker** (version 20.10+)
  ```bash
  docker --version
  ```

- **Docker Compose** (version 2.0+)
  ```bash
  docker-compose --version
  ```

- **Make** (GNU Make 3.81+)
  ```bash
  make --version
  ```

### Optional (for local development)

- **Python** 3.11+ (for backend development)
  ```bash
  python3 --version
  ```

- **Node.js** 18+ and **npm** (for frontend development)
  ```bash
  node --version
  npm --version
  ```

- **Git** (for version control)
  ```bash
  git --version
  ```

## Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/your-org/aether-monorepo.git
cd aether-monorepo
```

### 2. Start All Services

The easiest way to get started is using the Makefile:

```bash
make up
```

This command will:
- Pull required Docker images
- Create Docker volumes for data persistence
- Start all services in detached mode
- Wait for health checks to pass

**Services Started**:
- Neo4j (Graph Database) - Ports 7474, 7687
- Weaviate (Vector Database) - Port 8080
- Redis (Cache) - Port 6379
- Zookeeper - Port 2181
- Kafka (Event Streaming) - Port 9092
- Ingestion API (FastAPI) - Port 8000

### 3. Verify Services are Running

```bash
# Check service status
docker-compose ps

# View logs
make logs

# View specific service logs
docker-compose logs -f ingestion-api
```

### 4. Access Services

Once services are running, you can access:

- **Ingestion API**: http://localhost:8000
- **API Documentation**: http://localhost:8000/docs
- **API Health Check**: http://localhost:8000/health
- **Neo4j Browser**: http://localhost:7474
  - Username: `neo4j`
  - Password: `aether-secure-password`
- **Weaviate Console**: http://localhost:8080/v1
- **Web Dashboard**: http://localhost:3000 (requires separate setup)

## Testing the Setup

### Test the API

```bash
# Health check
curl http://localhost:8000/health

# Ingest sample data
curl -X POST http://localhost:8000/ingest \
  -H "Content-Type: application/json" \
  -d '{
    "source": "test-source",
    "event_type": "test_event",
    "payload": {
      "user_id": "123",
      "email": "test@example.com",
      "action": "test"
    }
  }'
```

### Test Neo4j

1. Open http://localhost:7474 in your browser
2. Login with credentials: `neo4j` / `aether-secure-password`
3. Run a test query:
   ```cypher
   MATCH (n) RETURN n LIMIT 10
   ```

### Test Weaviate

```bash
# Get schema
curl http://localhost:8080/v1/schema

# Query objects
curl http://localhost:8080/v1/objects
```

## Development Setup

### Backend Development

1. **Navigate to backend directory**:
   ```bash
   cd services/ingestion-api
   ```

2. **Create virtual environment**:
   ```bash
   python3 -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Create `.env` file**:
   ```env
   NEO4J_URI=bolt://localhost:7687
   NEO4J_USER=neo4j
   NEO4J_PASSWORD=aether-secure-password
   WEAVIATE_URL=http://localhost:8080
   REDIS_URL=redis://localhost:6379/0
   KAFKA_BOOTSTRAP_SERVERS=localhost:9092
   DEBUG=true
   ```

5. **Run locally**:
   ```bash
   uvicorn src.main:app --reload --host 0.0.0.0 --port 8000
   ```

### Frontend Development

1. **Navigate to frontend directory**:
   ```bash
   cd services/web-dashboard
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Run development server**:
   ```bash
   npm run dev
   ```

4. **Access dashboard**: http://localhost:3000

## Common Commands

### Service Management

```bash
# Start all services
make up

# Stop all services
make down

# Stop and remove volumes (⚠️ deletes data)
make down-volumes

# View logs
make logs

# Rebuild services
make rebuild
```

### Development Tasks

```bash
# Install dependencies
make install-deps

# Run tests
make test

# Lint code
make lint

# Clean up
make clean
```

## Troubleshooting

### Port Already in Use

If a port is already in use, you can modify `docker-compose.yml` to use different ports:

```yaml
ports:
  - "8001:8000"  # Change host port
```

### Services Not Starting

1. Check Docker is running: `docker ps`
2. Check logs: `make logs`
3. Verify ports are available: `lsof -i :8000`
4. Restart Docker daemon if needed

### Database Connection Issues

1. Ensure services are healthy: `docker-compose ps`
2. Check service logs: `docker-compose logs neo4j`
3. Verify environment variables in `docker-compose.yml`
4. Wait for health checks to pass (services may take 30-60 seconds to start)

### Neo4j License Issue

If Neo4j fails to start, ensure `NEO4J_ACCEPT_LICENSE_AGREEMENT=eval` is set in `docker-compose.yml`.

## Next Steps

- Read [[Development-Guide]] for detailed development workflows
- Explore [[API-Documentation]] for API usage
- Check [[Architecture]] for system design details
- Review [[Current-State]] for project status

## Getting Help

- **Documentation**: Check the `/docs` directory
- **Issues**: Open an issue on GitHub
- **FAQ**: See [[FAQ]] for common questions

---

**Related Pages**: [[Development-Guide]], [[API-Documentation]], [[Project-Overview]]

