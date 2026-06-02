# AWS Learning Roadmap for Fullstack Developers

A structured guide to learning AWS from scratch, organized by phase. Each phase builds on the previous one.

---

## Roadmap

| Phase | Topics |
|-------|--------|
| [Phase 1 — Foundation](./phase-1-foundation/) | IAM, Regions & AZs, CLI & SDKs |
| [Phase 2 — Core Compute & Storage](./phase-2-core-compute-storage/) | EC2, S3, Lambda, VPC |
| [Phase 3 — Databases](./phase-3-databases/) | RDS, DynamoDB, ElastiCache |
| [Phase 4 — Networking & Delivery](./phase-4-networking-delivery/) | Route 53, CloudFront, ALB |
| [Phase 5 — App Services & APIs](./phase-5-app-services-apis/) | API Gateway, SQS, SNS, Cognito |
| [Phase 6 — Containers & Deployment](./phase-6-containers-deployment/) | ECS, ECR, CodePipeline |
| [Phase 7 — Observability & Security](./phase-7-observability-security/) | CloudWatch, Secrets Manager, WAF |

---

## How to use this repo

Start at Phase 1 and work through each folder in order. Every feature has its own `README.md` with concepts, CLI commands, and SDK code examples in JavaScript and Python.

Each phase builds on the previous one — VPC knowledge is needed before RDS, IAM is needed before everything.

---

## Prerequisites

- An AWS account (free tier is enough to start)
- AWS CLI v2 installed and configured
- Node.js 20+ or Python 3.11+
- Basic understanding of HTTP, databases, and backend development