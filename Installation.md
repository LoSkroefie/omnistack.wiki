# OmniStack Installation Guide

This guide will walk you through the process of installing and setting up OmniStack on your system.

## System Requirements

### Minimum Requirements
- Python 3.13+
- 4GB RAM
- 20GB disk space
- Docker and Docker Compose
- Git

### Recommended Requirements
- 8GB+ RAM
- 50GB+ SSD storage
- Multi-core processor
- Docker Desktop with Kubernetes

## Installation Methods

### 1. Local Installation

1. Clone the repository:
```bash
git clone https://github.com/LoSkroefie/omnistack.git
cd omnistack
```

2. Create and activate virtual environment:
```bash
# Linux/Mac
python -m venv venv
source venv/bin/activate

# Windows
python -m venv venv
.\venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Set up environment variables:
```bash
cp .env.example .env
# Edit .env with your configuration
```

### 2. Docker Installation

1. Clone the repository:
```bash
git clone https://github.com/LoSkroefie/omnistack.git
cd omnistack
```

2. Build and start services:
```bash
docker-compose up -d
```

### 3. Production Installation

1. Clone the repository:
```bash
git clone https://github.com/LoSkroefie/omnistack.git
cd omnistack
```

2. Configure production environment:
```bash
cp .env.example .env.prod
# Edit .env.prod with production settings
```

3. Start production services:
```bash
docker-compose -f docker-compose.prod.yml up -d
```

## Configuration

### Environment Variables

Key environment variables to configure:

```env
# API Settings
API_HOST=0.0.0.0
API_PORT=8000
DEBUG=false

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

### Database Setup

1. PostgreSQL setup:
```bash
# Create database
createdb omnistack

# Run migrations
alembic upgrade head
```

2. MongoDB setup:
```bash
# Create database and user
mongo
> use omnistack
> db.createUser({
    user: "omnistack",
    pwd: "password",
    roles: ["readWrite"]
})
```

## Verification

### 1. Check Installation

1. Verify API server:
```bash
curl http://localhost:8000/health
```

2. Check services:
```bash
docker-compose ps
```

### 2. Run Tests

```bash
# Run test suite
pytest

# Run with coverage
pytest --cov=omnistack tests/
```

## Common Issues

### 1. Database Connection

If you encounter database connection issues:
1. Verify database is running
2. Check connection string in .env
3. Ensure database user has correct permissions
4. Check network connectivity

### 2. Docker Issues

Common Docker problems:
1. Port conflicts - Check if ports are already in use
2. Memory limits - Increase Docker memory allocation
3. Permission issues - Run with correct privileges
4. Network issues - Check Docker network settings

### 3. Python Environment

Python-related issues:
1. Version mismatch - Ensure Python 3.13+
2. Virtual environment - Verify activation
3. Package conflicts - Check requirements.txt
4. Path issues - Verify Python path

## Next Steps

After installation:
1. Follow the [Quick Start Guide](Quick-Start-Guide)
2. Read the [Development Guide](Development-Guide)
3. Check [API Documentation](API-Reference)
4. Join the [Community](Contributing-Guide#getting-help)
