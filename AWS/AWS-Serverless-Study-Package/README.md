# AWS Serverless Study Package

Package 19 in the DevOps study series. This package explains serverless architecture on AWS: Lambda, API Gateway, EventBridge, SQS, SNS, Step Functions, DynamoDB, S3 events, AWS SAM, security, resilience, observability, scaling, deployment, and cost.

## Included files

- `AWS-Serverless-Study-Notes.md` — detailed English notes with architecture patterns and examples
- `AWS-Serverless-Study-Notes-Roman-Urdu.md` — Roman Urdu companion notes
- `AWS-Serverless-Event-Driven-Architecture-Poster.png` — event sources, routing, compute, data, and destinations
- `AWS-Lambda-Reliability-and-Scaling-Poster.png` — invocation models, concurrency, retries, idempotency, and monitoring
- `AWS-Serverless-Interview-MCQ-model-25-Questions.html` — interactive quiz with timer, shuffled questions and choices, scoring, and explanations

## Study order

1. Read the English or Roman Urdu notes.
2. Trace API, queue, stream, and event-bus flows through the architecture poster.
3. Review Lambda failure and scaling behaviour on the reliability poster.
4. Practise the SAM template and design exercises.
5. Take the 25-question quiz and aim for at least 80%.

## Operational safety

- Assume at-least-once delivery and make event handlers idempotent.
- Use queues to absorb bursts and dead-letter queues to isolate poison messages.
- Protect downstream systems with concurrency, throttling, and backpressure.
- Use least-privilege execution roles and resource-based policies.
- Never place secrets or sensitive data in code, events, environment variables, or logs without proper protection.
- Monitor errors, throttles, duration, iterator age, queue age, and end-to-end user outcomes.

Prepared for Muhammad Khalid Khan.
