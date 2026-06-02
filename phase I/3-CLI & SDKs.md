# CLI & SDKs

## What they are

**CLI** — a command-line tool you install on your machine. You run `aws` commands in your terminal to talk to AWS. Think of it as the console UI, but scriptable.

**SDK** — a library you import inside your application code. You call functions in JavaScript, Python, or any supported language. Under the hood, both CLI and SDK do the exact same thing — they make signed HTTP requests to AWS APIs.

> **Mental model:** CLI = your terminal's curl-like tool for AWS. SDK = the AWS client library you import in your app.

---

## Installing the CLI (v2)

```bash
# macOS
brew install awscli

# Linux
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o awscliv2.zip
unzip awscliv2.zip && sudo ./aws/install

# verify
aws --version
```

---

## Configuring credentials (do this once)

```bash
aws configure

# It will prompt for:
AWS Access Key ID:     AKIAIOSFODNN7EXAMPLE
AWS Secret Access Key: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
Default region name:   eu-west-3
Default output format: json
```

This creates two files:

```ini
# ~/.aws/credentials
[default]
aws_access_key_id = AKIA...
aws_secret_access_key = wJal...

# ~/.aws/config
[default]
region = eu-west-3
output = json
```

The SDK automatically reads these same files — configure once, both CLI and SDK work.

---

## CLI command structure

Every CLI command follows: `aws <service> <action> --options`

```
aws → service → action → --flag value → --region (optional)
```

### Examples

```bash
aws s3 ls                                           # list all your buckets
aws s3 ls s3://my-bucket/                           # list files in a bucket
aws s3 cp ./file.txt s3://my-bucket/file.txt        # upload a file
aws s3 sync ./dist s3://my-bucket/                  # sync a whole folder

aws lambda list-functions --region eu-west-3        # list Lambda functions
aws lambda invoke --function-name my-fn \
  --payload '{"key":"val"}' out.json

aws dynamodb list-tables --region eu-west-3
aws dynamodb get-item --table-name users \
  --key '{"id":{"S":"user-123"}}'

aws iam list-roles
aws iam get-role --role-name my-lambda-role
```

### Useful flags

| Flag | Description |
|------|-------------|
| `--region` | Target a specific region |
| `--output table` | Human-readable table instead of JSON |
| `--output text` | Plain text, useful for scripting |
| `--query` | JMESPath filter — e.g. `--query 'Buckets[].Name'` |
| `--dry-run` | Check permissions without executing (EC2 commands) |
| `--profile` | Use a named credentials profile — e.g. `--profile production` |

---

## SDK in JavaScript (Node.js)

AWS SDK v3 is modular — install only the clients you need.

```bash
npm install @aws-sdk/client-s3
npm install @aws-sdk/client-dynamodb
npm install @aws-sdk/client-lambda
```

The pattern is always the same: **create a client → create a command → send it**.

### S3 example

```javascript
import { S3Client, ListBucketsCommand, PutObjectCommand } from "@aws-sdk/client-s3";

const s3 = new S3Client({ region: "eu-west-3" });

// list buckets
const { Buckets } = await s3.send(new ListBucketsCommand({}));
console.log(Buckets.map(b => b.Name));

// upload a file
await s3.send(new PutObjectCommand({
  Bucket: "my-app-assets",
  Key: "uploads/photo.jpg",
  Body: fileBuffer,
  ContentType: "image/jpeg"
}));
```

### DynamoDB example

```javascript
import { DynamoDBClient, GetItemCommand, PutItemCommand } from "@aws-sdk/client-dynamodb";

const ddb = new DynamoDBClient({ region: "eu-west-3" });

// get a user
const { Item } = await ddb.send(new GetItemCommand({
  TableName: "users",
  Key: { id: { S: "user-123" } }
}));

// write a user
await ddb.send(new PutItemCommand({
  TableName: "users",
  Item: { id: { S: "user-456" }, name: { S: "Alice" } }
}));
```

> DynamoDB requires type annotations: `{ S: "text" }` for string, `{ N: "42" }` for number, `{ BOOL: true }` for boolean. Use `@aws-sdk/lib-dynamodb` (Document Client) to skip these annotations.

---

## SDK in Python (boto3)

```bash
pip install boto3
```

```python
import boto3

# S3
s3 = boto3.client('s3', region_name='eu-west-3')

response = s3.list_buckets()
for bucket in response['Buckets']:
    print(bucket['Name'])

s3.upload_file('photo.jpg', 'my-app-assets', 'uploads/photo.jpg')

# DynamoDB — resource interface is higher level
ddb = boto3.resource('dynamodb', region_name='eu-west-3')
table = ddb.Table('users')

response = table.get_item(Key={'id': 'user-123'})
user = response.get('Item')

table.put_item(Item={'id': 'user-456', 'name': 'Alice'})
```

boto3 has two interfaces: `client` (low-level, mirrors the raw API) and `resource` (higher-level, more Pythonic). For DynamoDB, `resource` is usually more pleasant.

---

## How authentication works

The CLI and SDK resolve credentials in this order, stopping at the first match:

| Priority | Source | Use case |
|----------|--------|----------|
| 1 | Explicit in code | Never — hardcoded secrets |
| 2 | Environment variables (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`) | CI/CD pipelines |
| 3 | `~/.aws/credentials` file | Local development |
| 4 | IAM role via instance metadata | Lambda, EC2, ECS — **best for production** |

In local dev you use `aws configure`. In production your Lambda or ECS task has an IAM role. The SDK handles both cases transparently — no credential logic in your code.

---

## The one rule that matters most

Never put AWS credentials in your code, in a `.env` file committed to git, or anywhere in your repository.

```bash
# add to your global gitignore
echo "~/.aws" >> ~/.gitignore_global
git config --global core.excludesfile ~/.gitignore_global
```

If you accidentally push an access key, rotate it immediately in IAM — AWS's own scanners will find it within minutes.