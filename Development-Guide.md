# Development Guide

Comprehensive guide for developers working on the Aether project.

## Table of Contents

1. [Local Development Setup](#local-development-setup)
2. [Project Structure](#project-structure)
3. [Development Workflow](#development-workflow)
4. [Code Standards](#code-standards)
5. [Testing](#testing)
6. [Debugging](#debugging)
7. [Common Tasks](#common-tasks)

## Local Development Setup

### Prerequisites

See [[Getting-Started]] for prerequisite installation instructions.

### Initial Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/your-org/aether-monorepo.git
   cd aether-monorepo
   ```

2. **Start infrastructure services**:
   ```bash
   make up
   ```

3. **Verify services are running**:
   ```bash
   docker-compose ps
   ```

### Backend Development

#### Python Environment Setup

```bash
cd services/ingestion-api

# Create virtual environment
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Install development dependencies
pip install pytest pytest-asyncio httpx ruff black
```

#### Environment Variables

Create a `.env` file in `services/ingestion-api/`:

```env
NEO4J_URI=bolt://localhost:7687
NEO4J_USER=neo4j
NEO4J_PASSWORD=aether-secure-password
WEAVIATE_URL=http://localhost:8080
REDIS_URL=redis://localhost:6379/0
KAFKA_BOOTSTRAP_SERVERS=localhost:9092
DEBUG=true
```

#### Running the Backend

```bash
# Development mode with auto-reload
uvicorn src.main:app --reload --host 0.0.0.0 --port 8000

# Production mode
uvicorn src.main:app --host 0.0.0.0 --port 8000
```

### Frontend Development

#### Node.js Environment Setup

```bash
cd services/web-dashboard

# Install dependencies
npm install

# Install development dependencies (if needed)
npm install --save-dev @types/node @types/react
```

#### Running the Frontend

```bash
# Development mode with hot reload
npm run dev

# Build for production
npm run build

# Start production server
npm start
```

## Project Structure

```
aether-monorepo/
├── .github/
│   └── workflows/          # CI/CD pipelines
├── docs/                   # Documentation
├── infra/
│   ├── k8s/               # Kubernetes Helm charts
│   └── terraform/         # Infrastructure as Code
├── services/
│   ├── ingestion-api/     # FastAPI backend
│   │   ├── src/
│   │   │   └── main.py    # Main application
│   │   ├── Dockerfile
│   │   └── requirements.txt
│   └── web-dashboard/     # Next.js frontend
│       ├── src/
│       │   └── app/       # Next.js App Router
│       ├── package.json
│       └── next.config.js
├── docker-compose.yml     # Local development stack
├── Makefile              # Development commands
└── README.md
```

## Development Workflow

### 1. Create a Feature Branch

```bash
git checkout -b feature/your-feature-name
```

### 2. Make Changes

- Write code following the code standards
- Add tests for new functionality
- Update documentation as needed

### 3. Test Locally

```bash
# Run tests
make test

# Lint code
make lint

# Check services
make logs
```

### 4. Commit Changes

```bash
git add .
git commit -m "feat: add new feature description"
```

Follow [Conventional Commits](https://www.conventionalcommits.org/):
- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation
- `style:` Code style changes
- `refactor:` Code refactoring
- `test:` Adding tests
- `chore:` Maintenance tasks

### 5. Push and Create Pull Request

```bash
git push origin feature/your-feature-name
```

Create a pull request on GitHub with:
- Clear description
- Related issues
- Screenshots (if UI changes)

## Code Standards

### Python (Backend)

#### Style Guide
- Follow [PEP 8](https://pep8.org/)
- Use type hints
- Maximum line length: 100 characters
- Use `ruff` for linting

#### Code Formatting

```bash
# Format code
ruff format .

# Check linting
ruff check .
```

#### Example Code Structure

```python
"""Module docstring."""

import logging
from typing import Optional

logger = logging.getLogger(__name__)


def function_name(param: str) -> Optional[str]:
    """
    Function docstring.
    
    Args:
        param: Parameter description
        
    Returns:
        Return value description
    """
    try:
        # Implementation
        return result
    except Exception as e:
        logger.error(f"Error: {e}")
        raise
```

### TypeScript/JavaScript (Frontend)

#### Style Guide
- Follow [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript)
- Use TypeScript for type safety
- Use ESLint for linting

#### Code Formatting

```bash
# Lint code
npm run lint

# Format code (if Prettier is configured)
npm run format
```

#### Example Component Structure

```typescript
'use client'

import { useState } from 'react'

interface ComponentProps {
  title: string
  onAction: () => void
}

export default function Component({ title, onAction }: ComponentProps) {
  const [state, setState] = useState<string>('')

  return (
    <div>
      <h1>{title}</h1>
      {/* Component content */}
    </div>
  )
}
```

## Testing

### Backend Testing

```bash
cd services/ingestion-api

# Run all tests
pytest

# Run with coverage
pytest --cov=src --cov-report=html

# Run specific test
pytest tests/test_main.py::test_health_check
```

### Frontend Testing

```bash
cd services/web-dashboard

# Run tests
npm test

# Run with coverage
npm test -- --coverage

# Run in watch mode
npm test -- --watch
```

### Integration Testing

```bash
# Start services
make up

# Run integration tests
pytest tests/integration/
```

## Debugging

### Backend Debugging

#### Using VS Code

Create `.vscode/launch.json`:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Python: FastAPI",
      "type": "python",
      "request": "launch",
      "program": "${workspaceFolder}/services/ingestion-api/src/main.py",
      "env": {
        "PYTHONPATH": "${workspaceFolder}/services/ingestion-api"
      },
      "justMyCode": true
    }
  ]
}
```

#### Using pdb

```python
import pdb; pdb.set_trace()  # Breakpoint
```

### Frontend Debugging

#### Using Browser DevTools

1. Open Chrome DevTools (F12)
2. Use React DevTools extension
3. Check Network tab for API calls
4. Use Console for logging

#### Using VS Code

Install "Debugger for Chrome" extension and configure launch.json.

### Database Debugging

#### Neo4j

```bash
# Access Neo4j Browser
open http://localhost:7474

# Query data
MATCH (n) RETURN n LIMIT 10
```

#### Redis

```bash
# Connect to Redis CLI
docker exec -it aether-redis redis-cli -a aether-redis-password

# Check keys
KEYS *

# Get value
GET key_name
```

## Common Tasks

### Adding a New Endpoint

1. **Define the route** in `src/main.py`:
   ```python
   @app.get("/new-endpoint")
   async def new_endpoint():
       return {"message": "Hello"}
   ```

2. **Add request/response models**:
   ```python
   class NewRequest(BaseModel):
       field: str
   ```

3. **Add tests**:
   ```python
   def test_new_endpoint(client):
       response = client.get("/new-endpoint")
       assert response.status_code == 200
   ```

### Adding a New Frontend Page

1. **Create page** in `src/app/new-page/page.tsx`
2. **Add navigation** in sidebar
3. **Add tests** if needed

### Updating Dependencies

#### Python

```bash
cd services/ingestion-api
pip install new-package
pip freeze > requirements.txt
```

#### Node.js

```bash
cd services/web-dashboard
npm install new-package
# package.json is automatically updated
```

### Database Migrations

> **Note**: Database migrations are not yet implemented but planned.

### Environment Variables

Add new environment variables to:
1. `docker-compose.yml` (for services)
2. `.env.example` (for documentation)
3. `src/main.py` Settings class (for backend)

## Performance Optimization

### Backend

- Use async/await for I/O operations
- Implement connection pooling
- Add caching where appropriate
- Profile with `cProfile`

### Frontend

- Use React.memo for expensive components
- Implement code splitting
- Optimize images
- Use Next.js Image component

## Troubleshooting

### Service Won't Start

1. Check logs: `docker-compose logs service-name`
2. Verify ports: `lsof -i :8000`
3. Check Docker: `docker ps`
4. Restart services: `make down && make up`

### Database Connection Issues

1. Verify service is running: `docker-compose ps`
2. Check connection string in `.env`
3. Test connection manually
4. Check firewall settings

### Build Failures

1. Clear caches: `make clean`
2. Rebuild: `make rebuild`
3. Check dependencies: `pip list` / `npm list`
4. Update dependencies if needed

---

**Related Pages**: [[Getting-Started]], [[API-Documentation]], [[Contributing]]

