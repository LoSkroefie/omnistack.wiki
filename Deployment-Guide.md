# OmniStack Deployment Guide

## Deployment Options

OmniStack supports multiple deployment options:

1. Docker Compose (Development)
2. Kubernetes (Production)
3. Cloud Platforms (AWS, GCP, Azure)

## Prerequisites

- Docker and Docker Compose
- Kubernetes cluster (for production)
- Domain name and SSL certificates
- Infrastructure access (cloud credentials)
- CI/CD pipeline

## 1. Docker Compose Deployment

### Development Environment

1. Build and start services:
```bash
docker-compose up --build
```

2. Environment variables in `.env`:
```env
API_HOST=0.0.0.0
API_PORT=8000
DEBUG=true
REDIS_URL=redis://redis:6379/0
```

3. Access services:
- API: http://localhost:8000
- Docs: http://localhost:8000/docs
- Metrics: http://localhost:8000/metrics

### Production Environment

1. Use production compose file:
```bash
docker-compose -f docker-compose.prod.yml up -d
```

2. Production environment variables:
```env
API_HOST=0.0.0.0
API_PORT=8000
DEBUG=false
REDIS_URL=redis://redis:6379/0
SSL_CERT_PATH=/etc/ssl/certs/server.crt
SSL_KEY_PATH=/etc/ssl/private/server.key
```

## 2. Kubernetes Deployment

### Prerequisites

- Kubernetes cluster
- kubectl configured
- Helm installed
- Container registry access

### Deployment Steps

1. Build and push Docker images:
```bash
# Build images
docker build -t your-registry/omnistack-api:latest .

# Push to registry
docker push your-registry/omnistack-api:latest
```

2. Deploy using Helm:
```bash
# Add Helm repo
helm repo add omnistack https://charts.jvrsoftware.com

# Install chart
helm install omnistack omnistack/omnistack \
    --namespace omnistack \
    --create-namespace \
    --values values.yaml
```

3. Configure values.yaml:
```yaml
api:
  replicas: 3
  resources:
    requests:
      cpu: 500m
      memory: 512Mi
    limits:
      cpu: 1000m
      memory: 1Gi
  
redis:
  enabled: true
  persistence:
    size: 10Gi

monitoring:
  prometheus:
    enabled: true
  grafana:
    enabled: true

ingress:
  enabled: true
  annotations:
    kubernetes.io/ingress.class: nginx
    cert-manager.io/cluster-issuer: letsencrypt-prod
  hosts:
    - host: api.yourdomain.com
      paths:
        - path: /
          pathType: Prefix
  tls:
    - secretName: omnistack-tls
      hosts:
        - api.yourdomain.com
```

4. Apply manifests:
```bash
kubectl apply -f k8s/
```

### Monitoring Setup

1. Install monitoring stack:
```bash
helm install monitoring prometheus-community/kube-prometheus-stack \
    --namespace monitoring \
    --create-namespace
```

2. Configure service monitors:
```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: omnistack
spec:
  selector:
    matchLabels:
      app: omnistack
  endpoints:
    - port: metrics
```

### Scaling

1. Horizontal scaling:
```bash
kubectl scale deployment omnistack-api --replicas=5
```

2. Vertical scaling:
```bash
kubectl edit deployment omnistack-api
```

## 3. Cloud Platform Deployment

### AWS Deployment

1. EKS Cluster Setup:
```bash
eksctl create cluster \
    --name omnistack \
    --region us-west-2 \
    --nodegroup-name standard-workers \
    --node-type t3.medium \
    --nodes 3 \
    --nodes-min 1 \
    --nodes-max 5
```

2. Configure AWS Load Balancer:
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  annotations:
    kubernetes.io/ingress.class: alb
    alb.ingress.kubernetes.io/scheme: internet-facing
spec:
  rules:
    - host: api.yourdomain.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: omnistack-api
                port:
                  number: 8000
```

### GCP Deployment

1. GKE Cluster Setup:
```bash
gcloud container clusters create omnistack \
    --num-nodes=3 \
    --machine-type=n1-standard-2 \
    --region=us-central1
```

2. Configure Cloud Load Balancer:
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  annotations:
    kubernetes.io/ingress.class: gce
spec:
  rules:
    - host: api.yourdomain.com
      http:
        paths:
          - path: /*
            pathType: ImplementationSpecific
            backend:
              service:
                name: omnistack-api
                port:
                  number: 8000
```

## Security Considerations

### 1. Network Security

- Use network policies to restrict traffic
- Enable TLS/SSL for all endpoints
- Implement WAF rules
- Use secure communication between services

### 2. Access Control

- Use RBAC for Kubernetes access
- Implement least privilege principle
- Rotate credentials regularly
- Use secrets management solution

### 3. Monitoring and Logging

- Set up alerting for security events
- Enable audit logging
- Monitor resource usage
- Track API access patterns

## Maintenance

### 1. Backup Strategy

- Regular database backups
- Configuration backups
- Disaster recovery plan
- Data retention policy

### 2. Updates and Patches

- Regular security updates
- Dependency updates
- Version control
- Rollback procedures

### 3. Performance Tuning

- Resource optimization
- Cache configuration
- Database indexing
- Load balancing settings

## Troubleshooting

### Common Issues

1. **Deployment Failures**
   - Check logs: `kubectl logs -f deployment/omnistack-api`
   - Verify resources: `kubectl describe pod omnistack-api`
   - Check events: `kubectl get events`

2. **Performance Issues**
   - Monitor metrics
   - Check resource usage
   - Analyze logs
   - Review configurations

3. **Network Issues**
   - Test connectivity
   - Check DNS
   - Verify security groups
   - Review network policies
