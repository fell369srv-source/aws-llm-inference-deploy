# AWS LLM Inference Deployment

<div align="center">
  <img src="https://img.shields.io/badge/AWS-ECS-blue?style=for-the-badge&logo=amazon-aws" alt="AWS ECS">
  <img src="https://img.shields.io/badge/Python-3.11+-blue?style=for-the-badge" alt="Python">
  <img src="https://img.shields.io/badge/Docker-24+-blue?style=for-the-badge&logo=docker" alt="Docker">
  <br>
  <a href="#architecture">Architecture</a> •
  <a href="#features">Features</a> •
  <a href="#deployment">Deployment</a> •
  <a href="#monitoring">Monitoring</a>
</div>

---

## 🎯 What is this?

**Production-grade LLM inference service** deployed on AWS ECS with auto-scaling, monitoring, and high availability.

## ✨ Features

- ✅ **ECS Fargate** for container orchestration
- ✅ **Application Auto Scaling** based on CPU utilization
- ✅ **CloudWatch** for monitoring and logging
- ✅ **S3** for model storage
- ✅ **Lambda** for model warmup
- ✅ **High availability** with multiple tasks

## 🏗️ Architecture

```
                    ┌─────────────────┐
                    │   Load Balancer │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │    ECS Service  │
                    │  (Auto-scaling) │
                    └────────┬────────┘
                             │
            ┌────────────────┼────────────────┐
            │                │                │
    ┌───────▼───────┐  ┌────▼─────┐  ┌──────▼──────┐
    │  Task #1      │  │ Task #2  │  │  Task #N    │
    │  (LLM App)    │  │(LLM App) │  │  (LLM App)  │
    └───────┬───────┘  └────┬─────┘  └──────┬──────┘
            │                │                │
            └────────────────┼────────────────┘
                             │
                    ┌────────▼────────┐
                    │    CloudWatch   │
                    │  (Monitoring)   │
                    └─────────────────┘
```

## 📊 Auto-scaling Configuration

| Metric | Min | Max | Scale-in | Scale-out |
|--------|-----|-----|----------|-----------|
| CPU Utilization | 2 tasks | 10 tasks | < 30% (5 min) | > 70% (2 min) |
| Memory | - | - | < 50% | > 80% |

## 🚀 Deployment

```bash
# Deploy infrastructure
aws cloudformation deploy   --template-file infra.yaml   --stack-name llm-inference   --capabilities CAPABILITY_NAMED_IAM

# Build and push Docker image
docker build -t llm-inference:latest .
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin <account>.dkr.ecr.us-east-1.amazonaws.com
docker push <account>.dkr.ecr.us-east-1.amazonaws.com/llm-inference:latest

# Update ECS task definition
aws ecs update-service   --cluster llm-inference   --service llm-inference   --force-new-deployment
```

## 📈 Monitoring Dashboard

Access CloudWatch dashboard at:
```
https://us-east-1.console.aws.amazon.com/cloudwatch/home?region=us-east-1#dashboards:name=llm-inference
```

### Key Metrics

- **Request Latency** (p50, p95, p99)
- **CPU Utilization**
- **Memory Usage**
- **Request Count**
- **Error Rate**

## 💰 Cost Optimization

- **Spot Instances** for non-critical workloads
- **S3 Intelligent-Tiering** for model storage
- **CloudWatch Logs** auto-expiration (30 days)

---

<div align="center">
  <strong>Built by Felipe Bianchi</strong> •
  <a href="https://github.com/fell369srv-source">GitHub</a> •
  <a href="mailto:felipecesarbianchi@gmail.com">Email</a>
</div>
