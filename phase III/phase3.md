# Phase 3 — Databases

Three database services covering different needs. Understanding when to use each is as important as knowing how to use them.

| # | Feature | What it does | Importance |
|---|---------|-------------|------------|
| 8 | [RDS](./RDS.md) | Managed relational databases (Postgres, MySQL) with backups and scaling | Must learn |
| 9 | [DynamoDB](./DYNAMODB.md) | Fully managed NoSQL — millisecond latency at any scale | Important |
| 10 | [ElastiCache](./ELASTICACHE.md) | In-memory caching (Redis) to reduce database load and speed up reads | Important |

---

## When to use which

| Situation | Service |
|-----------|---------|
| Complex relational data, joins, transactions, SQL | RDS |
| Simple key-value lookups, massive scale, serverless-friendly | DynamoDB |
| Cache frequent reads, sessions, rate limiting, pub/sub | ElastiCache (Redis) |

ElastiCache always sits in front of RDS or DynamoDB — it is an optimization layer, not a replacement.