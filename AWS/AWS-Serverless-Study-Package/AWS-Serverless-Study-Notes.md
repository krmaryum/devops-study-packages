# AWS Serverless Study Notes

## 1. What serverless means

Serverless does not mean that servers disappear. AWS manages provisioning, operating-system maintenance, capacity allocation, and much of the availability work. You focus on code, events, data, permissions, and service configuration.

Typical characteristics:

- no server provisioning or patching by the application team
- automatic scaling within configured quotas and downstream capacity
- pay for requests, execution, data, or state transitions rather than idle servers
- event-driven and managed-service integrations
- built-in availability, but application resilience is still your responsibility

Serverless is useful for APIs, automation, file processing, webhooks, scheduled jobs, streaming, mobile backends, and event-driven workflows. It may be a poor fit for long-running processes, specialized hosts, highly predictable workloads where dedicated capacity is cheaper, or software that requires extensive OS control.

## 2. Core AWS serverless services

| Need | Service |
| --- | --- |
| Run code | AWS Lambda |
| HTTP/REST/WebSocket front door | Amazon API Gateway |
| Many-to-many event routing | Amazon EventBridge event bus |
| Point-to-point event integration | EventBridge Pipes |
| One-time or recurring schedules | EventBridge Scheduler |
| Queue and buffer | Amazon SQS |
| Pub/sub fan-out | Amazon SNS |
| Workflow orchestration | AWS Step Functions |
| Key-value/document data | Amazon DynamoDB |
| Objects and file events | Amazon S3 |
| Streaming | Amazon Kinesis Data Streams / DynamoDB Streams |
| Infrastructure as code | AWS SAM / CloudFormation / CDK |
| Logs, metrics, traces | CloudWatch / X-Ray / OpenTelemetry |

The best architecture often connects managed services directly and uses Lambda only for business logic that genuinely needs code.

## 3. AWS Lambda mental model

A Lambda function consists of code or a container image, runtime, configuration, execution role, triggers, and optional layers. Lambda creates an **execution environment**, initializes extensions/runtime/code, then calls the handler for each invocation.

An environment may be reused. Therefore:

- initialize SDK clients and database connections outside the handler when safe
- reuse cached objects in `/tmp`, but never depend on reuse for correctness
- do not store durable state in memory or local disk
- clean up sensitive temporary data

A **cold start** includes environment initialization. A **warm invocation** reuses an existing environment. Cold-start impact depends on runtime, package size, initialization work, networking, and configuration. Provisioned concurrency keeps prepared environments ready for latency-sensitive workloads. SnapStart can reduce startup time for supported runtimes and configurations.

## 4. Invocation models and retries

### Synchronous invocation

The caller waits for the response. Examples include API Gateway and direct `Invoke`. Lambda returns a function error to the caller; the caller or invoking service normally decides whether to retry. Use clear timeouts and avoid a retry storm across multiple layers.

### Asynchronous invocation

The event is queued by Lambda and the caller receives acceptance. Examples include common S3 and EventBridge integrations. Lambda retries function errors by default, and you can configure maximum event age, retry attempts, dead-letter queues, and on-success/on-failure destinations.

### Event source mapping

Lambda polls a source such as SQS, Kinesis, or DynamoDB Streams and invokes the function with batches. Failure behaviour depends on the source.

- SQS messages become hidden for the visibility timeout and return if not deleted successfully.
- Kinesis and DynamoDB Streams preserve shard order; a failing batch may block later records in that shard.
- Configure batch size, batching window, retry limits, record age, bisect-on-error where supported, and failure destinations.
- Use partial batch responses so successfully processed SQS records are not retried with failed records.

Most event-driven systems provide **at-least-once delivery**, so duplicates are normal.

## 5. Idempotency

An idempotent handler produces the intended final state even when the same event is processed more than once.

Practical approach:

1. Give every business operation a stable idempotency key, such as order ID plus operation type.
2. Record the key and state in DynamoDB using a conditional write.
3. If the key already completed, return the stored result instead of repeating the side effect.
4. Handle in-progress records, timeouts, expiry, and failed operations deliberately.
5. Make external calls idempotent or use their idempotency token.

```python
def handler(event, context):
    order_id = event["orderId"]
    # Conditional write: create only if order_id does not already exist.
    # If already completed, return the prior result.
    # Perform the business action, then store COMPLETED state.
```

Retries, duplicate deliveries, network timeouts, and partial failures mean exactly-once side effects cannot be assumed merely because one service has a stronger workflow guarantee.

## 6. Concurrency and scaling

**Concurrency** is the number of function invocations executing at the same time. Approximate concurrency demand:

```text
concurrency ≈ requests per second × average duration in seconds
```

- **Account concurrency quota:** shared regional pool, subject to current quotas.
- **Reserved concurrency:** reserves capacity for a function and also limits its maximum concurrency.
- **Provisioned concurrency:** pre-initializes environments for predictable latency; it does not replace reserved-concurrency planning.

Scaling Lambda without protecting a database or third-party API can move the bottleneck downstream. Use reserved concurrency, SQS buffering, API throttling, batch sizing, connection reuse, and database-aware proxies or limits. Monitor `ConcurrentExecutions`, `Throttles`, duration, error rate, and downstream saturation.

## 7. Configuration and packaging

Functions can use ZIP archives or container images. Container image packaging changes the delivery format; it does not turn Lambda into a general long-running container platform.

Best practices:

- keep packages small and dependencies pinned
- use separate functions for distinct responsibilities
- set memory after measuring; CPU allocation increases with memory
- set timeout slightly above expected work, not automatically to the maximum
- use environment variables for non-secret configuration
- retrieve secrets from Secrets Manager or Parameter Store securely
- use layers only when they simplify shared dependency management
- publish versions and use aliases for stable environments and traffic shifting
- configure ephemeral storage only as needed; durable data belongs in managed storage

## 8. API Gateway

API Gateway is a managed front door for REST, HTTP, and WebSocket APIs. It can handle routing, authorization, throttling, transformations, monitoring, stages, and integrations.

- **HTTP API:** lower-cost, streamlined option for common HTTP proxy and JWT/OIDC use cases.
- **REST API:** broader feature set such as usage plans, API keys, advanced request/response transformation, and other mature REST features.
- **WebSocket API:** bidirectional connections with message routes.

Security options include IAM authorization, Cognito user pools/JWT authorizers, and Lambda authorizers. An API key identifies and meters a client for usage plans; it is not a complete authorization mechanism.

Return appropriate status codes and do not leak stack traces. Configure access logs, correlation IDs, CORS only for required origins/methods/headers, throttling, AWS WAF where applicable, and request validation. Clients should use bounded exponential backoff with jitter for retryable 429 and 5xx responses.

## 9. EventBridge, SNS, and SQS

These services solve different integration problems.

### EventBridge event bus

Routes events from many sources to zero or more targets using content-based rules. Use it for domain events, AWS service events, SaaS integrations, cross-account routing, archive/replay, and loose coupling.

### EventBridge Pipes

Connects one supported source to one target with optional filtering, transformation, and enrichment. It reduces custom integration code.

### Amazon SNS

Push-based pub/sub fan-out. One publication can reach SQS queues, Lambda functions, HTTP endpoints, email, and other supported subscribers. Use subscription filter policies to limit delivery.

### Amazon SQS

Pull-based durable queue that buffers bursts and decouples producer speed from consumer capacity.

- Standard queues provide high scale and at-least-once delivery with best-effort ordering.
- FIFO queues support ordering within message groups and deduplication features, with different throughput considerations.
- Visibility timeout must exceed processing time with room for retries.
- Redrive policy moves repeatedly failed messages to a dead-letter queue.
- Monitor age of oldest message, visible/in-flight counts, and DLQ growth.

Common fan-out pattern:

```text
Producer -> SNS topic -> SQS queue per consumer -> Lambda per queue
```

This gives each consumer independent buffering, retry, scaling, and failure isolation.

## 10. Step Functions

Step Functions coordinates workflows using Amazon States Language. Common states include Task, Choice, Parallel, Map, Wait, Pass, Succeed, and Fail. Put orchestration in the state machine instead of writing a large Lambda function that manually calls and retries every step.

- **Standard Workflow:** durable, auditable, long-running orchestration; exactly-once workflow execution unless Retry is configured; billed by state transitions.
- **Express Workflow:** high-volume, short-duration work; up to five minutes; asynchronous Express uses at-least-once execution and synchronous Express uses at-most-once execution; logging must be enabled for history.

Use built-in service integrations where possible. Configure `Retry` for transient faults with backoff and `Catch` for controlled recovery or compensation. A distributed business transaction may need a saga: perform compensating actions rather than pretending a cross-service ACID rollback exists.

## 11. DynamoDB in serverless applications

DynamoDB is a managed key-value and document database with single-digit millisecond performance at scale when the data model is sound.

- Design keys from access patterns, not from normalized relational habits.
- Spread high-volume traffic across partition-key values to avoid hot partitions.
- Use conditional writes for concurrency control and idempotency.
- Use transactions only when multiple-item atomicity is required.
- Use TTL for expiry, but do not treat deletion time as exact scheduling.
- DynamoDB Streams capture item-level changes for downstream processing.
- On-demand capacity suits unpredictable demand; provisioned capacity suits controlled demand and can use auto scaling.
- Use encryption, least privilege, point-in-time recovery, backups, and alarms.

Global secondary indexes provide alternative access patterns but add write and storage cost. Eventual consistency is the default for many reads; choose strongly consistent reads only when supported and required.

## 12. S3 event processing

A common pattern is:

```text
Client -> presigned S3 upload -> object-created event -> SQS -> Lambda -> result store
```

Presigned URLs keep large files out of API Gateway and Lambda payloads. Use different input and output prefixes or buckets to avoid recursively triggering the same function. Validate object type and size; do not trust a filename alone. Expect duplicate or out-of-order notifications and make processing idempotent.

## 13. Security

- Give each function a dedicated least-privilege execution role.
- Distinguish the execution role from a resource-based policy that permits a service/account to invoke the function.
- Restrict permissions to exact actions and resource ARNs; apply conditions where useful.
- Keep secrets out of code, layers, images, event payloads, and logs.
- Encrypt environment variables and data with appropriate KMS controls.
- Validate and authorize every request; authentication alone is not object-level authorization.
- Protect public APIs with throttling, WAF, validation, and abuse monitoring.
- Pin dependencies, scan artifacts, and sign trusted deployment packages where required.
- Use VPC attachment only when private-resource access requires it; plan DNS, routes, endpoints/NAT, and address capacity.
- Use separate accounts and deployment roles for environments.

## 14. Observability

For Lambda, monitor invocations, errors, duration percentiles, throttles, concurrency, async event age, and destination/DLQ failures. For queues and streams, monitor message age, depth, in-flight messages, DLQ count, iterator age, and consumer lag.

Use structured JSON logs with request ID, correlation ID, function version, service, environment, and business operation. Never log tokens, secrets, or unnecessary personal data. Use embedded metrics or custom metrics for business outcomes. X-Ray or OpenTelemetry traces help follow a request across API Gateway, Lambda, and downstream services.

Alarms should describe user impact and have an owner and runbook. A low Lambda error rate can still hide a completely failed low-volume workflow, so include business-success and end-to-end signals.

## 15. Resilience patterns

- **Timeout:** stop waiting before an upstream timeout expires.
- **Retry:** only transient failure, with exponential backoff, jitter, and a limit.
- **DLQ/failure destination:** isolate events requiring investigation or redrive.
- **Queue:** absorb burst and provide backpressure.
- **Idempotency:** make duplicate delivery safe.
- **Circuit breaker:** stop repeated calls to an unhealthy dependency.
- **Bulkhead:** isolate capacity by function, queue, account, or concurrency limit.
- **Load shedding:** reject or defer low-priority work under pressure.
- **Compensation:** reverse earlier business actions in a saga.

Never blindly redrive a DLQ. Fix the cause, validate message age/schema, use controlled batches, and watch downstream health.

## 16. AWS SAM and deployment

AWS SAM extends CloudFormation with shorthand serverless resources. The SAM CLI supports initialization, build, local invocation, API simulation, validation, deployment, logs, and pipeline setup.

```yaml
Transform: AWS::Serverless-2016-10-31
Resources:
  OrdersFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: src/
      Handler: app.handler
      Runtime: python3.12
      Timeout: 10
      MemorySize: 512
      Events:
        OrdersApi:
          Type: HttpApi
          Properties:
            Path: /orders
            Method: POST
```

Useful commands:

```bash
sam validate --lint
sam build
sam local invoke OrdersFunction -e events/order.json
sam local start-api
sam deploy --guided
sam logs -n OrdersFunction --stack-name serverless-demo --tail
```

Local emulation is valuable but does not reproduce every cloud permission, quota, network, or service behaviour. Use automated tests in an AWS test account before production.

Publish Lambda versions and move an alias progressively with CodeDeploy/SAM deployment preferences and CloudWatch alarms. Rollback must consider data migrations and side effects, not only code versions.

## 17. Cost optimization

- Remove unnecessary invocations through filtering at EventBridge, SNS, or event source mappings.
- Tune memory by measuring both duration and cost; more memory may finish faster.
- Batch queue/stream records when latency requirements allow.
- Avoid chatty Step Functions designs and unnecessary API calls.
- Set log retention and avoid excessive debug logs or high-cardinality metrics.
- Control retries so a failure does not multiply cost.
- Compare provisioned concurrency cost with actual latency requirements.
- Monitor DynamoDB capacity mode, indexes, scans, and backup/storage usage.

Cost optimization must not remove resilience, security, or evidence required to operate safely.

## 18. Architecture example: order service

```text
Client
  -> API Gateway HTTP API
  -> CreateOrder Lambda
  -> DynamoDB conditional write
  -> EventBridge OrderCreated
       -> SQS fulfilment queue -> Fulfilment Lambda
       -> SQS notification queue -> Notification Lambda
       -> Step Functions payment/shipping workflow
  -> CloudWatch metrics, logs, traces, alarms
```

Important decisions:

- API validates identity and request shape.
- `orderId` is the idempotency key.
- Conditional write prevents duplicate order creation.
- Event schema is versioned.
- Each consumer has its own queue and DLQ.
- Reserved concurrency protects payment and database dependencies.
- Workflow retries transient faults and compensates completed steps when required.

## 19. Interview distinctions

- Lambda runs code; API Gateway fronts APIs; Step Functions orchestrates workflows.
- EventBridge bus is many-to-many routing; Pipes is one source to one target.
- SNS pushes and fans out; SQS buffers and is polled.
- A DLQ stores failed messages for investigation; it does not repair them.
- Reserved concurrency reserves and caps; provisioned concurrency prepares environments.
- Execution role grants what a function may call; resource policy grants who may invoke it.
- Synchronous, asynchronous, and event-source-mapping failures retry differently.
- Serverless removes server management, not architecture, security, testing, or operations.

## 20. Practice tasks

1. Design an image-processing flow using presigned S3 upload, SQS, Lambda, DynamoDB, and a DLQ.
2. Explain how a duplicate SQS message can occur and how a conditional DynamoDB write makes processing safe.
3. Choose between EventBridge, SNS, SQS, and Step Functions for four different integration requirements.
4. Create a SAM template for HTTP API -> Lambda -> DynamoDB with least-privilege permissions.
5. Calculate expected concurrency for 200 requests/second with 300 ms average duration.
6. Write an alarm and rollback plan for a Lambda alias canary deployment.

## 21. Final mental model

```text
Event enters
  -> authenticate / validate / filter
  -> buffer or route
  -> invoke bounded, idempotent compute
  -> store durable state
  -> emit a versioned result event
  -> observe end-to-end outcome
  -> retry safely, isolate failure, or compensate
```

The central serverless skill is designing for events, duplicates, failure, scale, and ownership—not merely writing a small Lambda function.
