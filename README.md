# AWS LLM Inference Deployment

Production-grade LLM inference service on AWS ECS with auto-scaling.

## Architecture

- ECS Fargate for container orchestration
- Application Auto Scaling based on CPU utilization
- CloudWatch for monitoring and logging
- S3 for model storage
- Lambda for model warmup

## Deploy

```bash
aws cloudformation deploy --template-file infra.yaml --stack-name llm-inference
```
