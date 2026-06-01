# IAM — Identity and Access Management

## What it is

IAM is the authorization layer for your entire AWS account. Think of it like the middleware in your app that checks "does this caller have permission to do this action on this resource?" — except instead of checking JWT claims against routes, AWS checks IAM policies against API calls to any service.

IAM is **global** — there is no region selector. Users, roles, and policies you create work across all regions.

---

## The mental model

```
Who is making the request?   →  Identity (User, Role, Service)
What are they trying to do?  →  Action (s3:GetObject, lambda:InvokeFunction)
On what resource?            →  Resource (ARN)
Is it allowed?               →  Policy evaluation → Allow or Deny
```

---

## ARN — Amazon Resource Name

Every resource in AWS has a unique identifier called an ARN. Pattern:

```
arn:aws:SERVICE:REGION:ACCOUNT-ID:RESOURCE
```

Examples:
```
arn:aws:s3:::my-bucket/uploads/*
arn:aws:dynamodb:eu-west-3:123456789:table/users
arn:aws:lambda:eu-west-3:123456789:function:my-api
arn:aws:iam::123456789:role/my-lambda-role
```

---

## Building block 1 — Policies

A policy is a JSON document that defines permissions. It answers: on this resource, allow (or deny) these actions, under these conditions.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": "arn:aws:s3:::my-app-assets/*"
    }
  ]
}
```

### The four fields that matter

| Field | Description |
|-------|-------------|
| `Effect` | `Allow` or `Deny`. Explicit Deny always wins. |
| `Action` | Which API calls — e.g. `s3:GetObject`, `lambda:InvokeFunction`. Wildcards work: `s3:*` |
| `Resource` | Which specific thing — an ARN |
| `Condition` | Optional extra constraints — specific IP, HTTPS only, specific region |

### Effect toggle example

Allow:
```json
{ "Effect": "Allow", "Action": "s3:DeleteObject", "Resource": "arn:aws:s3:::prod-bucket/*" }
```
This grants permission. Any identity this policy is attached to can call `s3:DeleteObject`.

Deny:
```json
{ "Effect": "Deny", "Action": "s3:DeleteObject", "Resource": "arn:aws:s3:::prod-bucket/*" }
```
This explicitly denies deletion — even if another policy grants `s3:*`, the Deny wins.

---

## Building block 2 — Identities

### IAM User
A person or service with long-lived credentials — access key + secret. Like a user record in your DB with a permanent API key.

- Use for: human admins, CI bots (legacy approach)
- Has permanent credentials that must be rotated manually

### IAM Group
A collection of users that share policies. Like a role-based group in RBAC — attach a policy once, all group members inherit it.

- Use for: "all developers", "all ops"

### Root Account
The god-mode account created when you sign up. Has unrestricted access to everything.

- **Lock it down immediately** — enable MFA
- Never use root for day-to-day work

### Credential flow for users

```
Access key ID + Secret access key → AWS API call → IAM evaluates → Allow / Deny
```

> **Modern best practice:** Avoid long-lived IAM user credentials whenever possible. Use roles instead — they issue temporary credentials that expire automatically.

---

## Building block 3 — Roles

Roles are the most important IAM concept for developers. Instead of hardcoding credentials, you give a resource (Lambda, EC2, ECS task) a role, and it automatically gets temporary tokens.

### Role assumption flow

```
Lambda function → assumes role → STS issues temp creds → Lambda calls S3/DDB/etc
```

### A role has two parts

**Trust policy** — who is allowed to assume this role:
```json
{
  "Principal": {
    "Service": "lambda.amazonaws.com"
  },
  "Action": "sts:AssumeRole"
}
```

**Permission policies** — what the role can actually do once assumed:
```json
{
  "Effect": "Allow",
  "Action": "dynamodb:GetItem",
  "Resource": "arn:aws:dynamodb:*:*:table/users"
}
```

> In practice: every Lambda, ECS task, and EC2 instance you create should have an execution role. Your code never handles credentials — the AWS SDK picks them up automatically from the environment.

---

## Building block 4 — The Auth Engine

When any principal makes an AWS API call, IAM evaluates all applicable policies in this order:

| Priority | State | Meaning |
|----------|-------|---------|
| 1 | **Explicit Deny** | Any matching Deny policy, anywhere. Game over. |
| 2 | **Explicit Allow** | At least one policy grants it, no deny found. Access granted. |
| 3 | **Implicit Deny** | Nothing matched. Default is deny. No permission = no access. |

### Test yourself

- Policy A: `Allow s3:*` | Policy B: `Deny s3:DeleteObject` — can the principal delete?
  → **No** — explicit Deny in B beats Allow in A

- User has no policies, but is in a group with `Allow ec2:DescribeInstances` — can they describe?
  → **Yes** — group policies apply to members

- User has `Allow lambda:*` | No trust policy on role — can user assume the role?
  → **No** — the role's trust policy must also explicitly allow `sts:AssumeRole` for this user

---

## The hardest mindset shift

AWS defaults to **deny everything**. Unlike app frameworks where authenticated = can access most things, in IAM you start with zero permissions and grant upward.

Your Lambda can't even write its own logs unless you explicitly allow `logs:CreateLogGroup` and `logs:PutLogEvents`.

---

## Least privilege principle

Always grant the minimum permissions needed. Instead of `s3:*`, grant `s3:GetObject` and `s3:PutObject` on a specific bucket. Instead of `dynamodb:*`, grant only the operations your function actually calls.

---

## Managed vs inline policies

**AWS managed policies** — pre-written policies AWS maintains. Named clearly: `AmazonS3ReadOnlyAccess`, `AWSLambdaBasicExecutionRole`. Good starting point.

**Customer managed policies** — policies you write and maintain. Reusable across multiple identities.

**Inline policies** — policies embedded directly in a user or role. Not reusable. Avoid for most cases.

---

## Common mistakes

- Using the root account for day-to-day work
- Giving `*` permissions on all resources — always scope to specific ARNs
- Hardcoding access keys in code or committing them to git
- Forgetting that Lambda needs explicit permission to write logs
- Not understanding the difference between trust policy (who can assume) and permission policy (what they can do)