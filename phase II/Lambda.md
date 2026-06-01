# Lambda — Serverless Compute

## What it is

Lambda lets you run code without managing any servers. You write a function, upload it to AWS, and Lambda runs it in response to a trigger — an HTTP request, a file uploaded to S3, a message in a queue, a scheduled time, or dozens of other events. You pay only for the time your code actually runs, measured in milliseconds. When nothing is happening, you pay nothing.

> **Mental model shift:** With EC2 you have a server running 24/7 waiting for requests. With Lambda there is no server sitting idle — AWS spins up an execution environment when an event arrives, runs your function, and tears it down. You think in functions and events, not servers and processes.

---

## Core concepts

### Function
The unit of deployment. Contains your code, a runtime (Node.js, Python, Java, Go, etc.), environment variables, memory configuration, and an IAM execution role. Each function does one thing.

### Trigger
What invokes your function. Common triggers:

| Trigger | Use case |
|---------|----------|
| API Gateway | HTTP requests |
| S3 | File uploaded |
| SQS | Message in a queue |
| EventBridge | Scheduled cron or custom events |
| DynamoDB Streams | Database changes |
| SNS | Notifications |

### Execution role
The IAM role your function assumes when it runs. This is how your code gets permission to call other AWS services. If your function gets an access denied error, the execution role is missing that permission.

### Memory and timeout
- **Memory:** 128MB to 10GB. CPU scales proportionally — more memory = more CPU.
- **Timeout:** Maximum time before Lambda kills the function. Max is 15 minutes, but most functions should complete in seconds.

### Cold starts
When Lambda needs to create a new execution environment, the first invocation takes longer. Subsequent invocations reuse the warm environment and are fast. For latency-sensitive APIs this is worth knowing about.

---

## Function structure

Every Lambda function has a handler — the entry point Lambda calls when an event arrives. Receives two arguments: `event` (input data) and `context` (invocation metadata).

### JavaScript

```javascript
export const handler = async (event, context) => {
  console.log("Event:", JSON.stringify(event));

  const result = await doSomething(event.body);

  return {
    statusCode: 200,
    body: JSON.stringify({ message: "success", data: result }),
    headers: { "Content-Type": "application/json" }
  };
};
```

### Python

```python
import json

def handler(event, context):
    print("Event:", json.dumps(event))

    result = do_something(event['body'])

    return {
        'statusCode': 200,
        'body': json.dumps({'message': 'success', 'data': result}),
        'headers': {'Content-Type': 'application/json'}
    }
```

The shape of the event depends on the trigger. An API Gateway event has `body`, `headers`, `pathParameters`, `queryStringParameters`. An S3 event has `Records[0].s3.bucket.name` and `Records[0].s3.object.key`.

---

## Deploying via CLI

```bash
# zip your code
zip -r function.zip index.mjs node_modules/

# create a new function
aws lambda create-function \
  --function-name my-api \
  --runtime nodejs20.x \
  --role arn:aws:iam::123456789:role/my-lambda-role \
  --handler index.handler \
  --zip-file fileb://function.zip \
  --region eu-west-3

# update code after changes
aws lambda update-function-code \
  --function-name my-api \
  --zip-file fileb://function.zip \
  --region eu-west-3

# invoke manually for testing
aws lambda invoke \
  --function-name my-api \
  --payload '{"body": "{\"name\": \"Alice\"}"}' \
  --cli-binary-format raw-in-base64-out \
  response.json \
  --region eu-west-3

# set environment variables
aws lambda update-function-configuration \
  --function-name my-api \
  --environment Variables="{DB_URL=postgres://...,SECRET_KEY=abc123}" \
  --region eu-west-3
```

---

## Reading from S3 inside Lambda

```javascript
import { S3Client, GetObjectCommand } from "@aws-sdk/client-s3";

const s3 = new S3Client({ region: "eu-west-3" });

export const handler = async (event) => {
  const bucket = event.Records[0].s3.bucket.name;
  const key = decodeURIComponent(event.Records[0].s3.object.key.replace(/\+/g, " "));

  const { Body } = await s3.send(new GetObjectCommand({ Bucket: bucket, Key: key }));

  // Body is a stream — convert to string
  const content = await Body.transformToString();
  console.log("File content:", content);
};
```

Execution role needs `s3:GetObject` on that bucket. No credentials in code — the role handles it.

---

## Writing to DynamoDB inside Lambda

```javascript
import { DynamoDBClient, PutItemCommand } from "@aws-sdk/client-dynamodb";

const ddb = new DynamoDBClient({ region: "eu-west-3" });

export const handler = async (event) => {
  const body = JSON.parse(event.body);

  await ddb.send(new PutItemCommand({
    TableName: "users",
    Item: {
      id: { S: crypto.randomUUID() },
      name: { S: body.name },
      email: { S: body.email },
      createdAt: { S: new Date().toISOString() }
    }
  }));

  return {
    statusCode: 201,
    body: JSON.stringify({ message: "user created" })
  };
};
```

---

## Initialize SDK clients outside the handler

Lambda reuses execution environments between invocations. Initialize clients outside the handler so they are reused across warm invocations.

```javascript
// CORRECT — initialized once, reused
const s3 = new S3Client({ region: "eu-west-3" });
const ddb = new DynamoDBClient({ region: "eu-west-3" });

export const handler = async (event) => {
  // use s3 and ddb here
};
```

```javascript
// WRONG — re-initialized on every invocation
export const handler = async (event) => {
  const s3 = new S3Client({ region: "eu-west-3" });
};
```

---

## Environment variables and secrets

Never hardcode API keys or database URLs inside your function.

```javascript
// access environment variables normally
const dbUrl = process.env.DB_URL;
const apiKey = process.env.THIRD_PARTY_API_KEY;
```

For sensitive values — database passwords, API keys — use AWS Secrets Manager and fetch at cold start.

---

## Lambda Layers

Package shared dependencies as a Lambda Layer. Attach the layer to multiple functions. Keeps deployment packages small. Good for utility libraries or large SDKs shared across functions.

---

## Pricing model

| Factor | Detail |
|--------|--------|
| Invocations | Per request |
| Duration | Per millisecond × memory allocated |
| Free tier | 1M invocations/month + 400,000 GB-seconds |

A function with 128MB running for 100ms costs roughly $0.000002 per invocation. Most side projects run free or near-free.

---

## Common mistakes

- Forgetting execution role permissions — always check IAM first when you get access denied errors
- Initializing SDK clients inside the handler — wasteful, use module-level initialization
- Not wrapping logic in try/catch — uncaught exceptions mark the invocation as failed
- Using Lambda for tasks over 15 minutes — use SQS + smaller chunks or ECS instead
- Not handling errors per batch item when using SQS triggers