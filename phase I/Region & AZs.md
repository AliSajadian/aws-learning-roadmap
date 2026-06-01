# Regions & Availability Zones

## What they are

A **region** is a named geographic area where AWS runs data centers — e.g. `eu-west-3` = Paris. Each region is completely independent. Resources in one region cannot see resources in another unless you explicitly configure it.

An **Availability Zone (AZ)** is one or more physically separate data centers within a region. They are close enough to communicate with low latency, but far enough apart that a fire, flood, or power failure in one does not affect another.

> **Mental model:** A region is like a data center city. An AZ is like a building inside that city.

---

## Why it matters

- **Latency** — pick the region closest to your users
- **Resilience** — spread resources across AZs so one failure does not take down your app
- **Compliance** — GDPR requires EU personal data to stay in EU regions
- **Cost** — data transfer between regions costs money; within a region it is often free

---

## AWS regions (common ones for European developers)

| Region code | Location | AZ count |
|-------------|----------|----------|
| `eu-west-3` | Paris | 3 |
| `eu-west-1` | Ireland | 3 |
| `eu-central-1` | Frankfurt | 3 |
| `us-east-1` | N. Virginia (default) | 6 |
| `us-west-2` | Oregon | 4 |
| `ap-southeast-1` | Singapore | 3 |

> Since you are in Paris — `eu-west-3` is your home region. Pick it for the lowest latency to your own infrastructure.

---

## Example — eu-west-3 (Paris)

```
eu-west-3 (Paris region)
├── eu-west-3a  ← AZ a (separate physical building)
├── eu-west-3b  ← AZ b (~10-30km away, connected by low-latency fiber)
└── eu-west-3c  ← AZ c
```

Each AZ has independent power, cooling, and networking. A failure in `eu-west-3a` does not affect `eu-west-3b` or `eu-west-3c`.

---

## Single-AZ vs Multi-AZ

| | Single-AZ | Multi-AZ |
|--|-----------|----------|
| Cost | Lower | Higher |
| Risk | Hardware failure = downtime | One AZ fails, others continue |
| Use case | Dev environments | Production |

AWS best practice: always spread production resources across at least 2 AZs.

---

## AZ outage simulation

If `eu-west-3a` goes down in a multi-AZ setup:
- RDS primary is down → Multi-AZ failover promotes replica in `eu-west-3c` (~60 seconds)
- EC2 instances in `eu-west-3a` are lost → ALB stops routing to them, other AZs absorb traffic
- No data loss if RDS Multi-AZ was enabled

---

## Service scope — global vs regional vs AZ-specific

| Scope | Services | What it means |
|-------|----------|---------------|
| **Global** | IAM, Route 53, CloudFront, WAF | No region selector. One config applies everywhere. |
| **Regional** | S3, Lambda, DynamoDB, RDS, SQS, API Gateway, ECS, VPC | Created inside a specific region. Not visible in other regions. |
| **AZ-specific** | EC2 instances, EBS volumes, subnets | Tied to one AZ. An EBS volume in `eu-west-3a` can only attach to EC2 in `eu-west-3a`. |

---

## Developer rules

### Rule 1 — always specify your region

```bash
# CLI — always pass --region or set a default
aws s3 ls --region eu-west-3

# configure a default permanently
aws configure set default.region eu-west-3
```

### Rule 2 — set region in your SDK client

```javascript
import { S3Client } from "@aws-sdk/client-s3";

const s3 = new S3Client({ region: "eu-west-3" });
// or set env var: AWS_DEFAULT_REGION=eu-west-3
```

### Rule 3 — resources don't cross regions automatically

- Lambda calling DynamoDB in the **same region** — fast, free, works out of the box
- Lambda in `eu-west-3` calling DynamoDB in `us-east-1` — adds latency and egress costs, needs explicit setup

### Rule 4 — AWS defaults to us-east-1

> A very common beginner mistake: create an S3 bucket in the console, then can't find it in the SDK because the SDK is pointing to a different region. Always check the region selector in the top-right corner of the console.

---

## Region choice is a one-way door

You cannot move a resource from `eu-west-3` to `eu-central-1` after creation. Some services (like S3) let you set up cross-region replication, but the original resource stays where it is. **Pick your region before you create anything.**

---

## S3 bucket names

S3 bucket names are globally unique across all accounts and regions — but the bucket itself still lives in one region. If someone else has `my-app`, you cannot use it. Pick the region closest to your users when creating the bucket.