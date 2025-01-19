# OmniStack API Reference

## Overview

The OmniStack API provides RESTful endpoints for accessing AI-powered software development tools. All endpoints are available via HTTP/HTTPS and follow REST conventions.

## Base URL

```
http://localhost:8000
```

For production, use your deployed domain:
```
https://api.yourdomain.com
```

## Authentication

### JWT Authentication

All API requests require a valid JWT token in the Authorization header:

```http
Authorization: Bearer <your_jwt_token>
```

To obtain a token, use the authentication endpoint:

```http
POST /auth/token
Content-Type: application/json

{
    "username": "your_username",
    "password": "your_password"
}
```

Response:
```json
{
    "access_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9...",
    "token_type": "bearer",
    "expires_in": 3600
}
```

## Rate Limiting

Rate limits are enforced based on subscription tiers:

| Tier | Requests/Minute | Burst Size |
|------|----------------|------------|
| Free | 60 | 10 |
| Pro | 300 | 50 |
| Enterprise | 1000 | 100 |

Rate limit headers in responses:
```http
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 59
X-RateLimit-Reset: 60
```

## Endpoints

### AI Services

#### Code Analysis

```http
POST /api/v1/analyze
Content-Type: application/json
Authorization: Bearer <token>

{
    "code": "def example():\n    print('hello')",
    "context": {
        "language": "python",
        "project_type": "web"
    },
    "use_cache": true
}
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
    },
    "timestamp": "2025-01-19T01:56:02+02:00"
}
```

#### Code Optimization

```http
POST /api/v1/optimize
Content-Type: application/json
Authorization: Bearer <token>

{
    "code": "for i in range(len(items)):\n    print(items[i])",
    "context": {
        "performance_priority": "high"
    }
}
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
    },
    "timestamp": "2025-01-19T01:56:02+02:00"
}
```

### Monitoring

#### Health Check

```http
GET /health
```

Response:
```json
{
    "status": "healthy",
    "timestamp": "2025-01-19T01:56:02+02:00",
    "services": {
        "ai_services": {
            "status": "healthy",
            "models_loaded": true
        },
        "config": "healthy",
        "telemetry": "healthy"
    },
    "metrics": {
        "cpu_usage": 45.2,
        "memory_usage": 1024576,
        "request_count": {
            "/api/v1/analyze": 150,
            "/api/v1/optimize": 75
        }
    }
}
```

#### Metrics

```http
GET /metrics
```

Response:
```text
# HELP omnistack_requests_total Total number of requests
# TYPE omnistack_requests_total counter
omnistack_requests_total{endpoint="/api/v1/analyze",status="success"} 150
omnistack_requests_total{endpoint="/api/v1/optimize",status="success"} 75

# HELP omnistack_request_latency_seconds Request latency in seconds
# TYPE omnistack_request_latency_seconds histogram
omnistack_request_latency_seconds_bucket{endpoint="/api/v1/analyze",le="0.1"} 120
omnistack_request_latency_seconds_bucket{endpoint="/api/v1/analyze",le="0.5"} 145
```

## Error Handling

All errors follow a consistent format:

```json
{
    "detail": "Error message",
    "code": "ERROR_CODE",
    "timestamp": "2025-01-19T01:56:02+02:00",
    "path": "/api/v1/analyze",
    "request_id": "req_123456"
}
```

Common HTTP Status Codes:
- 400: Bad Request
- 401: Unauthorized
- 403: Forbidden
- 404: Not Found
- 429: Too Many Requests
- 500: Internal Server Error

## Best Practices

1. **Authentication**
   - Store tokens securely
   - Refresh tokens before expiration
   - Never expose tokens in URLs

2. **Rate Limiting**
   - Implement exponential backoff
   - Cache responses when possible
   - Monitor rate limit headers

3. **Error Handling**
   - Implement proper error handling
   - Log errors with request IDs
   - Use appropriate status codes

4. **Security**
   - Store tokens securely
   - Use HTTPS in production
   - Validate all inputs

## API Versioning

The API uses semantic versioning. The current version is v1.0.0.

### Version Headers
Include the API version in the request header:
```http
X-API-Version: v1.0
```

### Version Compatibility
- Major version changes (v1.0 to v2.0) may include breaking changes
- Minor version changes (v1.1 to v1.2) add functionality in a backward-compatible manner
- Patch version changes (v1.0.1 to v1.0.2) include backward-compatible bug fixes

### Deprecation Policy
- APIs are deprecated with a minimum 6-month notice
- Deprecated endpoints return a `Deprecation` header
- Migration guides are provided for major version changes

## OpenAPI/Swagger Documentation

Interactive API documentation is available at:
```
http://localhost:8000/docs
```

The OpenAPI specification is available at:
```
http://localhost:8000/openapi.json
```
