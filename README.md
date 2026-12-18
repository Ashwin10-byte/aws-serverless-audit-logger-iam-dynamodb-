# aws-serverless-audit-logger-iam-dynamodb-
Zero-cost AWS serverless audit-logging architecture in us-east-2 built with Python 3.15 Lambda (proj3-event-processor), a least-privilege IAM execution role (proj3-lambda-role), on-demand DynamoDB (proj3-audit-events), and CloudWatch Logs.
## Architecture Design

```mermaid
flowchart LR
    Caller["Manual Test Invocation<br/>(Lambda Console Payload)"] --> Lambda["AWS Lambda<br/>proj3-event-processor<br/>(Python 3.15, us-east-2)"]
    Role["IAM Execution Role<br/>proj3-lambda-role<br/>(Least-Privilege Inline Policy)"] -.->|"Assumed at runtime"| Lambda

    Lambda -->|"dynamodb:PutItem<br/>(us-east-2 table ARN)"| DDB["Amazon DynamoDB<br/>proj3-audit-events<br/>(On-Demand, PK: eventId)"]
    Lambda -->|"logs:CreateLogGroup<br/>logs:CreateLogStream<br/>logs:PutLogEvents"| CWL["Amazon CloudWatch Logs<br/>/aws/lambda/proj3-event-processor"]
```
Components & Security Posture
Region & Cost Posture: Deployed in us-east-2 without VPC networking components or provisioned capacity units, keeping lab usage within free-tier / pay-per-request boundaries ($0 target).

DynamoDB Audit Table (proj3-audit-events): On-demand capacity mode (DynamoDB Standard table class, AWS-owned encryption key) with partition key eventId (String) and no sort key. Because PutItem is used on a partition-key-only table, writing with a duplicate eventId overwrites the existing item rather than appending a new version.

Least-Privilege IAM Role (proj3-lambda-role): Attached inline policy (proj3-lambda-least-privilege) restricts permissions to:

logs:CreateLogGroup, logs:CreateLogStream, and logs:PutLogEvents on arn:aws:logs:us-east-2:<ACCOUNT_ID>:log-group:/aws/lambda/proj3-event-processor:*

dynamodb:PutItem on arn:aws:dynamodb:us-east-2:<ACCOUNT_ID>:table/proj3-audit-events

Lambda Handler (proj3-event-processor): Python 3.15 function (lambda_function.py) that normalizes eventId and source, attaches a UTC receivedAt timestamp and truncated payloadPreview, writes the item to proj3-audit-events, prints a {"status": "recorded", ...} JSON summary to CloudWatch Logs, and returns HTTP 200.

import json
import os
import uuid
from datetime import datetime, timezone
import boto3

dynamodb = boto3.resource("dynamodb", region_name="us-east-2")
TABLE_NAME = os.environ.get("AUDIT_TABLE_NAME", "proj3-audit-events")
table = dynamodb.Table(TABLE_NAME)


def lambda_handler(event, context):
    event_id = event.get("eventId") or event.get("id") or str(uuid.uuid4())
    source = event.get("source", "manual-test")
    timestamp = datetime.now(timezone.utc).isoformat()

    item = {
        "eventId": str(event_id),
        "source": str(source),
        "receivedAt": timestamp,
        "payloadPreview": json.dumps(event)[:500],
    }

    table.put_item(Item=item)

    log_entry = {
        "status": "recorded",
        "eventId": item["eventId"],
        "source": item["source"],
        "table": TABLE_NAME,
    }
    print(json.dumps(log_entry))

    return {
        "statusCode": 200,
        "body": json.dumps(log_entry),
    }

    Verification
Test Payload: Ran a synchronous test event in the Lambda console:
{
  "eventId": "test-001",
  "source": "lab.project3",
  "action": "smoke-test"
}
Execution Result: Confirmed Status: Succeeded with HTTP 200 and {"status": "recorded", "eventId": "test-001", "source": "lab.project3", "table": "proj3-audit-events"}
Storage & Logs: Verified item test-001 in proj3-audit-events (us-east-2) and confirmed the log stream under /aws/lambda/proj3-event-processor in CloudWatch Logs.

Cleanup / Teardown
To remove all lab resources after testing:

Delete Lambda function proj3-event-processor in us-east-2.

Delete CloudWatch log group /aws/lambda/proj3-event-processor in us-east-2.

Delete DynamoDB table proj3-audit-events in us-east-2.

Delete IAM role proj3-lambda-role (and its inline policy proj3-lambda-least-privilege).
