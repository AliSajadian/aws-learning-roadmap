# RDS — Relational Database Service

## What it is

RDS is a managed relational database service. Instead of installing and managing PostgreSQL or MySQL yourself on an EC2 instance — handling backups, patches, replication, failover — AWS does all of that for you. You get a database endpoint, connect to it like any normal database, and AWS handles the operational work underneath.

**Supported engines:** PostgreSQL, MySQL, MariaDB, Oracle, SQL Server, and Amazon Aurora.

For most fullstack developers, **PostgreSQL or Aurora PostgreSQL** is the go-to choice.

---

## Core concepts

### DB Instance
The actual database server. You pick the engine (e.g. PostgreSQL 15), the instance class, and the storage size.

Instance classes follow the same naming pattern as EC2:
- `db.t3.micro` — free tier, development
- `db.m6g.large` — production-grade general purpose

### DB Subnet Group
A collection of subnets across multiple AZs designated for RDS. Always use **private subnets** — your database should never be in a public subnet.

### Multi-AZ Deployment
AWS maintains a synchronous standby replica in a different AZ. If the primary fails, AWS automatically fails over — typically in under 2 minutes — with no changes needed in your application because the endpoint stays the same.

**This is the most important RDS feature for production. Always enable it.**

### Read Replicas
Asynchronous copies of your database that serve read traffic. Unlike Multi-AZ standbys (failover only), read replicas are actually used to reduce load on the primary.

- Up to 15 read replicas for Aurora
- Up to 5 for standard RDS engines

### Automated Backups
Run daily during a backup window. Retain transaction logs continuously, allowing point-in-time restore within your retention period (up to 35 days).

### Parameter Groups
Configuration files for your database engine. Instead of editing `postgresql.conf` directly, create a parameter group and set values like `max_connections`, `shared_buffers`. Attach the group to your DB instance.

---

## Creating an RDS instance

### Create a subnet group first

```bash
aws rds create-db-subnet-group \
  --db-subnet-group-name my-db-subnet-group \
  --db-subnet-group-description "Private subnets for RDS" \
  --subnet-ids subnet-0abc subnet-0def subnet-0ghi \
  --region eu-west-3
```

### Create the instance

```bash
aws rds create-db-instance \
  --db-instance-identifier my-postgres \
  --db-instance-class db.t3.micro \
  --engine postgres \
  --engine-version 15.4 \
  --master-username dbadmin \
  --master-user-password supersecretpassword \
  --allocated-storage 20 \
  --db-subnet-group-name my-db-subnet-group \
  --vpc-security-group-ids sg-0rds123 \
  --no-publicly-accessible \
  --backup-retention-period 7 \
  --region eu-west-3
```

Always pass `--no-publicly-accessible`. This ensures the database has no public IP.

### Check status and get endpoint

```bash
# check status
aws rds describe-db-instances \
  --db-instance-identifier my-postgres \
  --region eu-west-3 \
  --query 'DBInstances[0].DBInstanceStatus'

# get endpoint
aws rds describe-db-instances \
  --db-instance-identifier my-postgres \
  --region eu-west-3 \
  --query 'DBInstances[0].Endpoint.Address'
```

The endpoint looks like `my-postgres.cxyz123.eu-west-3.rds.amazonaws.com`.

---

## Connecting from Lambda (Node.js)

```javascript
import { Client } from "pg";

// initialize outside the handler for connection reuse
let client;

async function getClient() {
  if (!client) {
    client = new Client({
      host: process.env.DB_HOST,
      port: 5432,
      database: process.env.DB_NAME,
      user: process.env.DB_USER,
      password: process.env.DB_PASSWORD,
      ssl: { rejectUnauthorized: false }
    });
    await client.connect();
  }
  return client;
}

export const handler = async (event) => {
  const db = await getClient();

  const result = await db.query(
    "SELECT * FROM users WHERE id = $1",
    [event.pathParameters.id]
  );

  return {
    statusCode: 200,
    body: JSON.stringify(result.rows[0])
  };
};
```

Store credentials as Lambda environment variables. For passwords, use Secrets Manager.

---

## RDS Proxy — solving the Lambda connection problem

Lambda creates many concurrent execution environments, each opening their own database connection. 500 concurrent Lambda invocations = 500 simultaneous connections. PostgreSQL maxes out around 100 connections on small instances.

**RDS Proxy** is a connection pooler managed by AWS. All Lambda invocations connect to the proxy, which maintains a small pool of real connections to the database and multiplexes them. You replace the RDS endpoint with the RDS Proxy endpoint — transparent to your code.

```bash
aws rds create-db-proxy \
  --db-proxy-name my-rds-proxy \
  --engine-family POSTGRESQL \
  --auth '[{"AuthScheme":"SECRETS","SecretArn":"arn:aws:secretsmanager:...","IAMAuth":"DISABLED"}]' \
  --role-arn arn:aws:iam::123456789:role/rds-proxy-role \
  --vpc-subnet-ids subnet-0abc subnet-0def \
  --vpc-security-group-ids sg-0proxy123 \
  --region eu-west-3
```

> For any Lambda + RDS architecture with more than trivial traffic, RDS Proxy is not optional.

---

## Storing credentials securely

Never hardcode database credentials. Use Secrets Manager.

```bash
aws secretsmanager create-secret \
  --name prod/myapp/db \
  --secret-string '{"username":"dbadmin","password":"supersecretpassword","host":"my-postgres.cxyz123.eu-west-3.rds.amazonaws.com","dbname":"myapp"}' \
  --region eu-west-3
```

```javascript
import { SecretsManagerClient, GetSecretValueCommand } from "@aws-sdk/client-secrets-manager";

const sm = new SecretsManagerClient({ region: "eu-west-3" });
let dbCredentials;

async function getCredentials() {
  if (!dbCredentials) {
    const { SecretString } = await sm.send(new GetSecretValueCommand({
      SecretId: "prod/myapp/db"
    }));
    dbCredentials = JSON.parse(SecretString);
  }
  return dbCredentials;
}
```

---

## Aurora vs standard RDS

| Feature | Standard RDS | Aurora |
|---------|-------------|--------|
| Storage | Fixed, manual scaling | Auto-grows in 10GB increments up to 128TB |
| Read replica replication | Replay write-ahead logs | Shares storage layer — near-instantaneous |
| Failover time | ~1-2 minutes | ~30 seconds |
| Cost | Cheaper minimum | Higher minimum, better at scale |

**Aurora Serverless v2** — capacity scales automatically in fine-grained increments based on load. When traffic is low it scales almost to zero. Great for variable workloads.

---

## Useful CLI commands

```bash
# list all DB instances
aws rds describe-db-instances --region eu-west-3

# take a manual snapshot
aws rds create-db-snapshot \
  --db-instance-identifier my-postgres \
  --db-snapshot-identifier my-postgres-snapshot-20240527 \
  --region eu-west-3

# modify instance class
aws rds modify-db-instance \
  --db-instance-identifier my-postgres \
  --db-instance-class db.t3.small \
  --apply-immediately \
  --region eu-west-3

# delete instance
aws rds delete-db-instance \
  --db-instance-identifier my-postgres \
  --skip-final-snapshot \
  --region eu-west-3
```

---

## Common mistakes

- Making RDS publicly accessible — always use `--no-publicly-accessible` and private subnets
- Not enabling Multi-AZ for production — hardware failure means manual recovery measured in hours
- Not planning for Lambda connection limits — set up RDS Proxy from the start
- Wrong security group — RDS security group must allow inbound on port 5432 from your Lambda's security group
- Using `--apply-immediately` carelessly — some modifications cause a brief outage