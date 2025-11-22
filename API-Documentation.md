# API Documentation

Complete reference for the Aether Ingestion API.

## Base URL

- **Local Development**: `http://localhost:8000`
- **Production**: `https://api.aether.example.com` (TBD)

## Authentication

> **Note**: Authentication is currently not implemented for development. Production deployments will require API keys or OAuth2 tokens.

## Endpoints

### Health Check

Check the health status of the API and its dependencies.

**Endpoint**: `GET /health`

**Response**:
```json
{
  "status": "healthy",
  "service": "aether-ingestion-api",
  "version": "1.0.0",
  "dependencies": {
    "neo4j": "connected",
    "weaviate": "configured",
    "redis": "configured",
    "kafka": "configured"
  }
}
```

**Status Codes**:
- `200 OK`: Service is healthy
- `503 Service Unavailable`: Service is unhealthy

**Example**:
```bash
curl http://localhost:8000/health
```

---

### Ingest Data

Ingest data from external sources into Aether. The endpoint automatically sanitizes PII and stores metadata.

**Endpoint**: `POST /ingest`

**Request Body**:
```json
{
  "source": "customer-portal",
  "event_type": "user_action",
  "payload": {
    "user_id": "12345",
    "action": "login",
    "email": "user@example.com",
    "timestamp": "2024-01-15T10:30:00Z"
  },
  "timestamp": "2024-01-15T10:30:00Z",
  "metadata": {
    "environment": "production",
    "version": "1.2.3"
  }
}
```

**Request Schema**:
- `source` (string, required): Data source identifier
- `event_type` (string, required): Type of event being ingested
- `payload` (object, required): Event payload data
- `timestamp` (string, optional): Event timestamp (ISO 8601 format)
- `metadata` (object, optional): Additional metadata

**Response**:
```json
{
  "status": "success",
  "message": "Data ingested successfully",
  "ingestion_id": "550e8400-e29b-41d4-a716-446655440000",
  "sanitized_payload": {
    "user_id": "12345",
    "action": "login",
    "email": "[REDACTED]",
    "timestamp": "2024-01-15T10:30:00Z"
  }
}
```

**Response Schema**:
- `status` (string): Ingestion status ("success" or "error")
- `message` (string): Status message
- `ingestion_id` (string): Unique ingestion identifier (UUID)
- `sanitized_payload` (object, optional): Payload with PII redacted

**Status Codes**:
- `200 OK`: Data ingested successfully
- `400 Bad Request`: Invalid request data
- `422 Unprocessable Entity`: Validation error
- `500 Internal Server Error`: Server error

**Example**:
```bash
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

**PII Sanitization**:
- Email addresses are automatically replaced with `[REDACTED]`
- Sanitization is recursive and handles nested objects
- Original payload is not stored, only sanitized version

---

## Data Models

### IngestRequest

```python
{
  "source": str,              # Required: Data source identifier
  "event_type": str,          # Required: Type of event
  "payload": dict,            # Required: Event payload
  "timestamp": str,           # Optional: ISO 8601 timestamp
  "metadata": dict            # Optional: Additional metadata
}
```

### IngestResponse

```python
{
  "status": str,              # "success" or "error"
  "message": str,             # Status message
  "ingestion_id": str,        # UUID
  "sanitized_payload": dict   # Optional: Sanitized payload
}
```

## Error Handling

### Error Response Format

```json
{
  "status": "error",
  "message": "Error description",
  "detail": "Detailed error information (debug mode only)"
}
```

### Common Error Codes

- `400 Bad Request`: Invalid request format
- `422 Unprocessable Entity`: Validation error (Pydantic)
- `500 Internal Server Error`: Internal server error
- `503 Service Unavailable`: Service dependencies unavailable

### Example Error Response

```json
{
  "status": "error",
  "message": "Failed to ingest data: Database connection failed",
  "detail": "Connection timeout after 5 seconds"
}
```

## Rate Limiting

> **Note**: Rate limiting is not currently implemented but will be added in production.

Planned limits:
- **Free Tier**: 100 requests/hour
- **Pro Tier**: 1,000 requests/hour
- **Enterprise**: Custom limits

## Best Practices

### 1. Use HTTPS
Always use encrypted connections in production.

### 2. Implement Retry Logic
Handle transient failures gracefully:

```python
import requests
from time import sleep

def ingest_with_retry(data, max_retries=3):
    for attempt in range(max_retries):
        try:
            response = requests.post(
                "http://localhost:8000/ingest",
                json=data,
                timeout=10
            )
            response.raise_for_status()
            return response.json()
        except requests.exceptions.RequestException as e:
            if attempt == max_retries - 1:
                raise
            sleep(2 ** attempt)  # Exponential backoff
```

### 3. Validate Data Before Sending
Ensure data matches the expected schema before sending.

### 4. Handle Errors Gracefully
Always check response status codes and handle errors appropriately.

### 5. Log API Interactions
Log all API interactions for audit purposes.

### 6. Use Appropriate Timestamps
Use ISO 8601 format for timestamps: `2024-01-15T10:30:00Z`

## Interactive API Documentation

When the service is running, you can access interactive API documentation:

- **Swagger UI**: http://localhost:8000/docs
- **ReDoc**: http://localhost:8000/redoc

These provide:
- Interactive API testing
- Request/response examples
- Schema documentation
- Try-it-out functionality

## SDKs and Client Libraries

> **Note**: Official SDKs are planned but not yet available.

### Python Example

```python
import requests

class AetherClient:
    def __init__(self, base_url="http://localhost:8000"):
        self.base_url = base_url
    
    def health_check(self):
        response = requests.get(f"{self.base_url}/health")
        return response.json()
    
    def ingest(self, source, event_type, payload, timestamp=None, metadata=None):
        data = {
            "source": source,
            "event_type": event_type,
            "payload": payload
        }
        if timestamp:
            data["timestamp"] = timestamp
        if metadata:
            data["metadata"] = metadata
        
        response = requests.post(
            f"{self.base_url}/ingest",
            json=data
        )
        response.raise_for_status()
        return response.json()

# Usage
client = AetherClient()
result = client.ingest(
    source="my-app",
    event_type="user_action",
    payload={"user_id": "123", "action": "login"}
)
print(result["ingestion_id"])
```

## Webhooks

> **Note**: Webhook support is planned but not yet implemented.

Planned webhook events:
- `ingestion.success`
- `ingestion.failed`
- `compliance.violation`
- `risk.alert`

## Changelog

### Version 1.0.0 (Current)
- Initial API release
- Health check endpoint
- Data ingestion endpoint
- PII sanitization
- Neo4j integration

---

**Related Pages**: [[Getting-Started]], [[Development-Guide]], [[Architecture]]

