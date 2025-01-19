# OmniStack Development Guide

## Development Environment Setup

### Prerequisites

1. Python 3.13+
2. Docker and Docker Compose
3. Git
4. Redis
5. PostgreSQL
6. MongoDB

### Initial Setup

1. Clone the repository:
```bash
git clone https://github.com/LoSkroefie/omnistack.git
cd omnistack
```

2. Create and activate virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # Linux/Mac
.\venv\Scripts\activate   # Windows
```

3. Install dependencies:
```bash
pip install -r requirements.txt
pip install -r requirements-dev.txt  # Development dependencies
```

4. Set up pre-commit hooks:
```bash
pre-commit install
```

5. Start development services:
```bash
docker-compose up -d redis prometheus
```

### Environment Configuration

Create `.env` file:
```bash
cp .env.example .env
```

Required environment variables:
```env
# API Settings
API_HOST=localhost
API_PORT=8000
DEBUG=true

# Authentication
JWT_SECRET=your-secret-key
JWT_ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30

# Database
POSTGRES_URL=postgresql://user:pass@localhost:5432/omnistack
MONGODB_URL=mongodb://localhost:27017/omnistack

# Redis
REDIS_URL=redis://localhost:6379/0

# AI Services
MODEL_CACHE_SIZE=1000
MODEL_BATCH_SIZE=32

# Monitoring
PROMETHEUS_PORT=9090
SENTRY_DSN=your-sentry-dsn
```

## Project Structure

```
omnistack/
├── ai_core/               # AI service implementations
│   ├── context_analyzer.py
│   ├── predictive_debugger.py
│   ├── code_optimizer.py
│   └── service_manager.py
├── api/                   # API endpoints and routing
│   ├── main.py
│   ├── routes/
│   └── middleware/
├── auth/                  # Authentication services
│   ├── auth_service.py
│   └── models.py
├── config/               # Configuration management
│   ├── config_manager.py
│   └── feature_flags.py
├── monitoring/           # Monitoring and telemetry
│   ├── metrics_collector.py
│   └── telemetry.py
├── tests/               # Test suite
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── docs/                # Documentation
├── scripts/             # Utility scripts
└── docker/             # Docker configurations
```

## Development Workflow

### 1. Code Style

We use:
- Black for code formatting
- isort for import sorting
- flake8 for linting
- mypy for type checking

Run formatters:
```bash
# Format code
black .

# Sort imports
isort .

# Run linter
flake8 .

# Type checking
mypy .
```

### 2. Testing

#### Running Tests

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=omnistack tests/

# Run specific test file
pytest tests/unit/test_context_analyzer.py

# Run tests matching pattern
pytest -k "test_analyze"
```

#### Writing Tests

Example test:
```python
from omnistack.ai_core.context_analyzer import ContextAnalyzer

def test_context_analysis():
    analyzer = ContextAnalyzer()
    result = analyzer.analyze_code(
        code="def example(): pass",
        context={"language": "python"}
    )
    
    assert result.quality_score >= 0.0
    assert result.quality_score <= 1.0
    assert "suggestions" in result.__dict__
```

### 3. Git Workflow

1. Create feature branch:
```bash
git checkout -b feature/your-feature
```

2. Make changes and commit:
```bash
git add .
git commit -m "feat: add new feature"
```

3. Push changes:
```bash
git push origin feature/your-feature
```

4. Create Pull Request

### 4. Documentation

We use MkDocs for documentation:

1. Install MkDocs:
```bash
pip install mkdocs mkdocs-material
```

2. Serve documentation locally:
```bash
mkdocs serve
```

3. Build documentation:
```bash
mkdocs build
```

## Monitoring and Observability

### Metrics
- Prometheus metrics available at `/metrics`
- Key metrics:
  - Request latency
  - Error rates
  - Resource usage
  - AI model performance
  - Cache hit/miss rates

### Logging
- Structured JSON logging
- Log levels: DEBUG, INFO, WARNING, ERROR, CRITICAL
- Context-aware logging with request IDs
- Log rotation and retention policies

### Tracing
- OpenTelemetry integration
- Distributed tracing across services
- Trace sampling configuration
- Integration with popular tracing backends

### Alerts
- Prometheus AlertManager integration
- Customizable alert rules
- Multiple notification channels
- Alert aggregation and grouping

## Local Development

### 1. Running the API Server

Start the development server:
```bash
uvicorn api.main:app --reload
```

### 2. Docker Development

Build and run services:
```bash
# Build images
docker-compose build

# Start services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

## Debugging

### 1. Using debugger

```python
import pdb; pdb.set_trace()
```

### 2. Logging

```python
import logging

logger = logging.getLogger(__name__)
logger.debug("Debug message")
logger.info("Info message")
logger.warning("Warning message")
logger.error("Error message")
```

## Best Practices

1. **Code Quality**
   - Write descriptive variable and function names
   - Add docstrings to all functions and classes
   - Keep functions small and focused
   - Use type hints

2. **Testing**
   - Write tests before implementing features (TDD)
   - Maintain high test coverage
   - Use meaningful test names
   - Test edge cases

3. **Git**
   - Write clear commit messages
   - Keep commits focused
   - Rebase feature branches
   - Review code before pushing

4. **Documentation**
   - Keep documentation up to date
   - Document all public APIs
   - Include examples in documentation
   - Document configuration options

## Troubleshooting

### Common Issues

1. **Database Connection**
   - Check connection string
   - Verify database is running
   - Check credentials

2. **Redis Connection**
   - Verify Redis is running
   - Check Redis URL
   - Check port availability

3. **API Issues**
   - Check logs for errors
   - Verify environment variables
   - Check service dependencies

4. **Docker Issues**
   - Check Docker logs
   - Verify port mappings
   - Check resource allocation
