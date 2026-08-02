# AWS Serverless Study Notes — Roman Urdu

## 1. Serverless ka matlab

Serverless ka matlab yeh nahin ke servers hotay hi nahin. AWS servers, OS patching aur capacity ka bohat sa kaam manage karta hai. Aap code, events, data, permissions aur configuration par focus karte hain.

Serverless APIs, automation, file processing, webhooks, scheduled jobs, streaming aur event-driven workflows ke liye acha hai. Long-running process, special host requirement ya full OS control ke liye doosra compute model behtar ho sakta hai.

Built-in availability ke bawajood application ki reliability, security aur data safety aap ki zimmedari rehti hai.

## 2. Core AWS services

| Zaroorat | Service |
| --- | --- |
| Code run karna | AWS Lambda |
| HTTP/REST/WebSocket API | API Gateway |
| Many-to-many event routing | EventBridge event bus |
| Point-to-point integration | EventBridge Pipes |
| Schedule | EventBridge Scheduler |
| Queue/buffer | Amazon SQS |
| Pub/sub fan-out | Amazon SNS |
| Workflow | Step Functions |
| Key-value/document data | DynamoDB |
| File/object events | Amazon S3 |
| Infrastructure as code | AWS SAM / CloudFormation / CDK |

Jahan managed services direct connect ho sakti hon, wahan sirf glue code ke liye extra Lambda na banayein.

## 3. Lambda mental model

Lambda function mein code ya container image, runtime, configuration, execution role, triggers aur optional layers hoti hain. Lambda execution environment initialize karta hai aur handler ko event deta hai.

Environment reuse ho sakta hai. SDK client ya safe database connection handler ke bahar initialize ki ja sakti hai. Lekin memory ya `/tmp` reuse ko correctness ke liye assume na karein; durable state managed storage mein rakhein.

**Cold start** mein environment initialization hoti hai. **Warm invocation** existing environment reuse karti hai. Package size, runtime, initialization aur networking cold-start latency ko affect karte hain. Provisioned concurrency latency-sensitive function ke environments pehle se ready rakh sakti hai.

## 4. Invocation aur retry models

### Synchronous

Caller response ka wait karta hai, misal API Gateway. Function error caller ko milta hai aur retry ka decision caller/invoking service karta hai.

### Asynchronous

Lambda event queue karta hai aur caller ko acceptance milti hai. Failure par default retries ho sakti hain. Maximum event age, retry attempts, DLQ aur on-failure destination configure karein.

### Event source mapping

Lambda SQS, Kinesis ya DynamoDB Streams ko poll karke batches process karta hai.

- SQS message visibility timeout tak hidden rehta hai; failure par dobara visible ho sakta hai.
- Stream ka failed batch shard ke aglay records rok sakta hai.
- Partial batch response se SQS ke successful records ko dobara process honay se bachaya ja sakta hai.
- Batch size, retry, record age aur failure destination carefully configure karein.

At-least-once delivery mein duplicate event normal hai.

## 5. Idempotency

Idempotent handler same event do ya zyada dafa process honay par bhi intended final result sirf aik dafa create karta hai.

1. Stable key use karein, jaise `orderId + operation`.
2. DynamoDB conditional write se key aur state record karein.
3. Completed key dobara aaye to previous result return karein.
4. In-progress, timeout aur failed state ka design karein.
5. External service ki idempotency token use karein.

Retry, duplicate aur partial failure ki wajah se exactly-once side effect assume na karein.

## 6. Concurrency aur scaling

Concurrency aik waqt mein chalne wali invocations ki tadaad hai:

```text
concurrency ≈ requests per second × average duration in seconds
```

- **Reserved concurrency:** function ke liye capacity reserve bhi karti aur maximum cap bhi lagati hai.
- **Provisioned concurrency:** environments ready rakhti hai taake startup latency kam ho.

Lambda ko unlimited scale karke database ya external API overload ki ja sakti hai. Reserved concurrency, SQS buffering, API throttling, batch size aur connection limits use karein. `ConcurrentExecutions`, `Throttles`, duration, errors aur downstream saturation monitor karein.

## 7. Configuration aur packaging

Lambda ZIP ya container image use kar sakti hai. Container image Lambda ko long-running container platform nahin banati.

- package chota aur dependencies pinned rakhein
- distinct responsibility ke liye distinct function
- memory performance test karke choose karein; memory ke sath CPU bhi barhta hai
- timeout expected work se thora zyada ho
- non-secret config environment variables mein
- secrets Secrets Manager ya Parameter Store se
- version publish karein aur alias se environment/traffic manage karein
- temporary storage ko durable storage na samjhein

## 8. API Gateway

API Gateway REST, HTTP aur WebSocket APIs ka managed front door hai. Yeh routing, authorization, throttling, logging aur backend integration handle karta hai.

- **HTTP API:** common proxy/JWT use case ke liye simple aur lower-cost option
- **REST API:** zyada features, usage plans aur advanced transformation
- **WebSocket API:** two-way real-time communication

IAM, Cognito/JWT ya Lambda authorizer use kiya ja sakta hai. API key usage aur identification ke liye hai; complete authorization nahin.

CORS ko sirf required origins/methods tak restrict karein. Access logs, request ID, validation, throttling aur zaroorat par WAF configure karein. Client retry bounded exponential backoff aur jitter ke sath kare.

## 9. EventBridge, SNS aur SQS

### EventBridge bus

Content rules ki bunyaad par many-to-many event routing. Domain events, AWS service events, SaaS, cross-account routing aur archive/replay ke liye useful.

### EventBridge Pipes

Aik source ko aik target se connect karta hai; filtering, transformation aur enrichment optional hain.

### SNS

Push-based pub/sub fan-out. Aik event multiple queues/functions/subscribers ko mil sakta hai.

### SQS

Durable pull-based queue jo burst absorb karti aur producer ko consumer se decouple karti hai.

- Standard queue: high scale, at-least-once, best-effort ordering
- FIFO: message group mein ordering aur deduplication features
- Visibility timeout processing time se bara rakhein
- Redrive policy repeated failure ko DLQ mein bhejti hai
- Oldest message age, queue depth aur DLQ growth monitor karein

Strong pattern:

```text
Producer -> SNS -> har consumer ki apni SQS -> Lambda
```

Har consumer ka retry, scaling aur failure doosray se isolate rehta hai.

## 10. Step Functions

Step Functions workflow orchestration service hai. Task, Choice, Parallel, Map, Wait, Succeed aur Fail common states hain. Bara Lambda function likh kar har call/retry manually manage karne ke bajaye workflow state machine mein rakhein.

- **Standard:** durable, auditable aur long-running; Retry ke baghair exactly-once workflow execution model
- **Express:** high-volume aur short-duration; maximum five minutes; asynchronous at-least-once aur synchronous at-most-once execution

Transient error ke liye bounded `Retry` with backoff aur controlled recovery ke liye `Catch` use karein. Distributed transaction mein compensation/saga ki zaroorat ho sakti hai.

## 11. DynamoDB

DynamoDB managed key-value/document database hai. Data model access patterns se start hota hai.

- partition key traffic distribute kare
- conditional writes concurrency aur idempotency ke liye
- transaction sirf required multi-item atomicity ke liye
- TTL expiry ke liye, exact scheduler nahin
- Streams item changes ko downstream bhejti hain
- unpredictable traffic ke liye on-demand capacity useful
- encryption, least privilege, backups aur point-in-time recovery configure karein

Global secondary index extra access pattern deta hai, lekin write aur storage cost barhata hai.

## 12. S3 event processing

```text
Client -> presigned S3 upload -> event -> SQS -> Lambda -> result store
```

Bari file ko API Gateway/Lambda se pass karne ke bajaye presigned URL se direct S3 upload karwayein. Input aur output ke separate prefixes/buckets use karein warna recursive trigger ho sakta hai. Duplicate aur out-of-order notifications expect karein.

## 13. Security

- har function ka dedicated least-privilege execution role
- execution role aur invoke permission wali resource policy ka difference samjhein
- exact actions/resources aur useful conditions
- secrets code, image, event aur logs se bahar
- sensitive config/data ko KMS controls ke sath encrypt karein
- authentication ke baad object-level authorization bhi check karein
- public API par validation, throttling, WAF aur abuse monitoring
- dependencies pin aur scan karein
- VPC sirf private access ki zaroorat par; routes, DNS, endpoints/NAT aur IP capacity plan karein
- environments ke separate accounts aur deployment roles

## 14. Observability

Lambda invocations, errors, p95/p99 duration, throttles, concurrency aur async event age monitor karein. Queue/stream ke liye depth, oldest message age, DLQ, iterator age aur consumer lag dekhein.

Structured JSON logs mein request ID, correlation ID, function version, service, environment aur business operation rakhein. Tokens, secrets aur unnecessary personal data log na karein. X-Ray/OpenTelemetry se end-to-end trace banayein.

Sirf Lambda error rate kafi nahin; successful orders ya user journey jaisa business signal bhi monitor karein.

## 15. Reliability patterns

- **Timeout:** upstream deadline se pehle stop
- **Retry:** sirf transient fault, backoff + jitter + limit
- **DLQ:** failed event isolate
- **Queue:** burst absorb aur backpressure
- **Idempotency:** duplicate safe
- **Circuit breaker:** unhealthy dependency ko repeated call rokna
- **Bulkhead:** capacity isolation
- **Compensation:** completed business step ko reverse karna

DLQ ko blind redrive na karein. Cause fix karein, schema/age validate karein, small batches use karein aur downstream health watch karein.

## 16. AWS SAM

AWS SAM, CloudFormation ko serverless shorthand resources deta hai. SAM CLI build, local test, validation, deploy, logs aur pipeline workflow mein madad karta hai.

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

```bash
sam validate --lint
sam build
sam local invoke OrdersFunction -e events/order.json
sam local start-api
sam deploy --guided
```

Local testing useful hai lekin cloud ke permissions, quotas, network aur complete service behaviour ko fully reproduce nahin karti. AWS test account mein automated integration test zaroor karein.

## 17. Cost optimization

- source par filtering se unnecessary invocation kam
- memory aur duration dono measure karke tune karein
- latency allow kare to batching
- retries ko limit karein
- log retention set aur excessive debug logging band
- Step Functions ke unnecessary states/calls kam
- provisioned concurrency sirf real latency need par
- DynamoDB scans, indexes aur capacity mode monitor

Cost bachate waqt reliability, security aur audit evidence remove na karein.

## 18. Order service example

```text
Client -> API Gateway -> CreateOrder Lambda
  -> DynamoDB conditional write
  -> EventBridge OrderCreated
       -> SQS fulfilment -> Lambda
       -> SQS notification -> Lambda
       -> Step Functions payment/shipping
```

`orderId` idempotency key hai. Event schema versioned hai. Har consumer ki queue aur DLQ alag hai. Reserved concurrency dependencies ko protect karti hai. Workflow transient error retry aur zaroorat par compensation karta hai.

## 19. Interview differences

- Lambda code run karta; API Gateway API front door; Step Functions workflow orchestrate karta hai.
- EventBridge bus many-to-many; Pipes one-source-to-one-target.
- SNS push/fan-out; SQS buffer/poll.
- DLQ failed message rakhti hai, repair nahin karti.
- Reserved concurrency reserve + cap; provisioned concurrency ready environment.
- Execution role batata function kya call kar sakta; resource policy batati kaun function invoke kar sakta.
- Synchronous, asynchronous aur event-source-mapping retries alag hoti hain.
- Serverless server management kam karta hai, operations aur architecture khatam nahin karta.

## 20. Final mental model

```text
Event
  -> authenticate / validate / filter
  -> buffer ya route
  -> bounded idempotent compute
  -> durable state
  -> versioned result event
  -> end-to-end observability
  -> safe retry, failure isolation ya compensation
```

Serverless ka asal skill sirf Lambda code likhna nahin; events, duplicates, failure, scaling aur ownership ka safe design banana hai.
