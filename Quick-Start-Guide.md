# OmniStack Quick Start Guide

This guide will help you get started with OmniStack quickly. Follow these steps to begin using the framework's core features.

## Prerequisites

Ensure you have:
- Completed the [Installation](Installation) process
- Python 3.13+
- Docker and Docker Compose
- Git

## Basic Setup

1. Start required services:
```bash
docker-compose up -d redis prometheus
```

2. Run the API server:
```bash
python -m uvicorn api.main:app --reload
```

3. Access the services:
- API Documentation: http://localhost:8000/docs
- Metrics: http://localhost:8000/metrics
- Health Check: http://localhost:8000/health

## First Steps

### 1. Authentication

Get an access token:

```bash
curl -X POST http://localhost:8000/auth/token \
  -H "Content-Type: application/json" \
  -d '{"username": "your_username", "password": "your_password"}'
```

Response:
```json
{
    "access_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9...",
    "token_type": "bearer",
    "expires_in": 3600
}
```

### 2. Code Analysis

Analyze your first piece of code:

```bash
curl -X POST http://localhost:8000/api/v1/analyze \
  -H "Authorization: Bearer your_token" \
  -H "Content-Type: application/json" \
  -d '{
    "code": "def example():\n    print(\"hello\")",
    "context": {
        "language": "python",
        "project_type": "web"
    }
}'
```

Response:
```json
{
    "status": "success",
    "data": {
        "quality_score": 0.85,
        "suggestions": [
            {
                "type": "style",
                "message": "Add function docstring",
                "severity": "low"
            }
        ],
        "context_analysis": {
            "complexity": "low",
            "maintainability": "high"
        }
    }
}
```

### 3. Code Optimization

Get optimization suggestions:

```bash
curl -X POST http://localhost:8000/api/v1/optimize \
  -H "Authorization: Bearer your_token" \
  -H "Content-Type: application/json" \
  -d '{
    "code": "for i in range(len(items)):\n    print(items[i])",
    "context": {
        "performance_priority": "high"
    }
}'
```

Response:
```json
{
    "status": "success",
    "data": {
        "suggestions": [
            {
                "type": "performance",
                "message": "Use enumerate() instead of range(len())",
                "severity": "medium",
                "improved_code": "for i, item in enumerate(items):\n    print(item)"
            }
        ]
    }
}
```

## Using the Python Client

### 1. Install the Client

```bash
pip install omnistack-client
```

### 2. Basic Usage

```python
from omnistack import OmniStack

# Initialize client
client = OmniStack(api_key="your_api_key")

# Analyze code
result = client.analyze_code(
    code="def example(): pass",
    context={"language": "python"}
)

# Get optimization suggestions
suggestions = client.optimize_code(
    code="for i in range(len(items)): print(items[i])"
)

# Print results
print(f"Quality Score: {result.quality_score}")
print("Suggestions:", suggestions)
```

## Monitoring Your Application

### 1. View Metrics

Access Prometheus metrics:
```bash
curl http://localhost:8000/metrics
```

### 2. Health Checks

Monitor service health:
```bash
curl http://localhost:8000/health
```

### 3. Logging

View logs:
```bash
# API logs
docker-compose logs -f api

# Redis logs
docker-compose logs -f redis
```

## Development Tools

### 1. API Documentation

Interactive API documentation is available at:
- Swagger UI: http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc

### 2. Testing

Run the test suite:
```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=omnistack tests/
```

### 3. Code Formatting

Format your code:
```bash
# Format code
black .

# Sort imports
isort .
```

## Next Steps

1. Explore the [API Reference](API-Reference) for detailed endpoint documentation
2. Read the [Development Guide](Development-Guide) for best practices
3. Learn about [deployment options](Deployment-Guide)
4. Join our [community](Contributing-Guide#getting-help)

## Common Tasks

### 1. Managing Services

```bash
# Start all services
docker-compose up -d

# Stop all services
docker-compose down

# Restart a specific service
docker-compose restart api
```

### 2. Updating

```bash
# Pull latest changes
git pull origin main

# Update dependencies
pip install -r requirements.txt

# Rebuild containers
docker-compose build
```

### 3. Troubleshooting

1. Check logs:
```bash
docker-compose logs -f
```

2. Verify service health:
```bash
docker-compose ps
```

3. Reset environment:
```bash
docker-compose down -v
docker-compose up -d
```
