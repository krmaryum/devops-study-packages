# AWS Monitoring and Operations — Study Notes

## 1. Operations is a continuous system

Cloud operations keeps workloads reliable, secure, performant, and cost-effective after deployment. The operating loop is:

**Understand → Observe → Detect → Triage → Contain → Remediate → Recover → Learn → Improve**

Successful operations combines people, documented process, telemetry, automation, and safe change. A dashboard without ownership does not operate a service. An alarm without a response action is noise.

Define service owners, business criticality, dependencies, support hours, escalation paths, and recovery objectives before an incident.

## 2. Observability signals

- **Metrics:** numeric time-series values such as latency, requests, CPU, queue depth, errors, and saturation.
- **Logs:** timestamped records containing event or application detail.
- **Traces:** request paths and timings across distributed components.
- **Events:** discrete state changes such as an instance stopping or deployment failing.
- **Profiles:** sampled code-resource usage for performance analysis where supported.

Signals must share useful context: account, Region, environment, service, version, resource, request/correlation ID, and owner. Do not use customer secrets or sensitive personal data as labels or log fields.

## 3. SLIs, SLOs, and symptoms

A **service-level indicator (SLI)** is a measurement of service behaviour, such as successful-request ratio or p95 latency. A **service-level objective (SLO)** is the target for that indicator over a period. An error budget represents the tolerated unreliability.

Alert on user-visible symptoms first: availability, error rate, latency, correctness, and freshness. Resource signals such as CPU are supporting evidence. The four golden signals—latency, traffic, errors, and saturation—provide a useful starting point.

Use percentiles for latency because averages can hide slow users. Every SLO must define scope, calculation, exclusions, time window, and data source.

## 4. Amazon CloudWatch metrics

CloudWatch stores metrics in namespaces. A metric is identified by namespace, name, and exact dimension set. Dimensions such as `InstanceId`, `LoadBalancer`, or `FunctionName` provide identity; they are not free-form search fields.

Many AWS services publish metrics automatically. Custom metrics can come from applications, embedded metric format, OpenTelemetry, or the CloudWatch agent. Standard and high-resolution metrics have different granularity and cost implications.

Useful metric practices:

- Record rates, counts, latency distributions, errors, and saturation.
- Avoid unbounded high-cardinality dimensions such as request IDs.
- Align periods and statistics with the response need.
- Use metric math for ratios and derived signals.
- Monitor quotas and downstream capacity, not only hosts.
- Centralize cross-account views where appropriate.

## 5. CloudWatch alarms

Metric alarms have `OK`, `ALARM`, and `INSUFFICIENT_DATA` states. Evaluation periods and datapoints-to-alarm control how many recent points must breach. Missing-data treatment can change an alarm result, so choose it deliberately.

Alarm actions can notify SNS, scale Auto Scaling groups, create Systems Manager OpsItems, or invoke supported automation. Composite alarms combine other alarm states and can reduce alert storms.

A strong alarm includes:

- Symptom and affected service.
- Severity and business impact.
- Owner and escalation destination.
- Dashboard and log-query links.
- Runbook and safe first actions.
- Expected false-positive behaviour.

Test alarms. A configured action is not proven until delivery and response are verified.

## 6. CloudWatch dashboards and cross-account observability

Dashboards combine metrics, logs, alarms, and text into an operational view. Organize them from user experience to dependencies rather than from a list of AWS resources:

1. SLO and customer symptoms.
2. Traffic and business transactions.
3. Application health and deployments.
4. Dependency and infrastructure saturation.
5. Recent events and active incidents.

CloudWatch cross-account observability can link source accounts to a monitoring account for centralized metrics, logs, and traces. Centralization must still preserve least privilege and account boundaries.

## 7. CloudWatch Logs

A log group normally represents a workload or function; log streams separate sources. Configure retention explicitly—indefinite retention can create unnecessary cost and compliance risk.

- **Logs Insights:** interactive queries over log data; scanned volume affects cost.
- **Metric filters:** extract numeric signals or patterns from log events.
- **Subscription filters:** stream matching log events to supported destinations for processing.
- **Anomaly detection:** identifies unusual patterns to support investigation.
- **Export/subscription:** supports longer-term analytics patterns when designed correctly.

Use structured JSON logs with timestamp, severity, service, environment, version, request ID, operation, result, and duration. Redact secrets. Avoid logging the same high-volume event at several layers without purpose.

## 8. CloudWatch agent and infrastructure telemetry

Basic EC2 service metrics do not include guest memory or filesystem usage. The CloudWatch agent can collect OS metrics, logs, traces, processes, GPU metrics, and custom measurements from EC2 and supported external nodes.

Store agent configuration centrally, deploy it consistently, and monitor agent health. Decide aggregation dimensions carefully; dropping instance identity can reduce cost but may remove diagnostic detail. Agent credentials should come from a least-privilege role.

## 9. Distributed observability

CloudWatch Application Signals and AWS X-Ray/OpenTelemetry-compatible telemetry can show service maps, request latency, errors, and dependency timing. CloudWatch Container Insights supports container environments, while Lambda Insights adds Lambda runtime visibility. Synthetics canaries test endpoints on a schedule, and CloudWatch RUM observes real-user browser experience.

Sampling controls trace volume and cost. Pass correlation/trace context across asynchronous queues and services where supported. A trace explains one request path; aggregate metrics determine whether the issue is widespread.

## 10. AWS CloudTrail

CloudTrail records AWS account activity and API events. It answers **who called what API, when, from where, with which resource, and what response occurred**.

- **Management events:** control-plane actions such as creating a subnet or attaching an IAM policy.
- **Data events:** high-volume resource operations such as S3 object access or Lambda invocation; configure deliberately because cost can be significant.
- **Network activity events:** selected network-related access activity where supported.
- **Insights events:** unusual management-event activity where configured.

Event history provides the last 90 days of management events in one Region and is separate from trails. Create a multi-Region trail, or an organisation trail for multi-account coverage, to deliver an ongoing record to protected S3 storage. Use log-file validation, encryption, restricted bucket access, retention, and alerts for changes to logging.

CloudTrail does not replace application logs or CloudWatch metrics. It records API activity, not guest-OS command history unless another tool records it.

### Current CloudTrail Lake note

AWS documentation states that CloudTrail Lake stopped accepting new customers after **May 31, 2026**; existing customers can continue using it. New operational designs should verify current availability and use supported alternatives such as protected trails and approved analytics services rather than assuming new Lake enrolment.

## 11. AWS Config

AWS Config records supported resource configurations and relationships over time. A configuration recorder captures configuration items and a delivery channel sends snapshots/history to supported destinations.

- **Config rules** evaluate whether resource configuration is compliant.
- **Conformance packs** bundle rules and remediation definitions.
- **Aggregators** provide multi-account and multi-Region configuration views.
- **Advanced queries** search current configuration state.
- **Remediation** can invoke Systems Manager Automation where configured.

AWS Config is primarily detective: a noncompliant result does not automatically block the original change. Preventive controls such as IAM policies, SCPs, CloudFormation controls, and service-specific policies operate at different layers.

Recording scope affects completeness and cost. Enable required resource types in every relevant Region, including global-resource considerations, and monitor recorder/delivery health.

## 12. CloudWatch versus CloudTrail versus Config

| Need | Primary service |
|---|---|
| CPU, latency, errors, logs, alarms | CloudWatch |
| Who changed a security group | CloudTrail |
| What the security group configuration was and whether it complies | AWS Config |

Real incident investigations often use all three: CloudWatch identifies the symptom, CloudTrail identifies the change actor/API, and Config shows configuration history.

## 13. Amazon EventBridge and operational automation

EventBridge event buses route matching events from AWS services, custom applications, or SaaS sources to targets. A rule matches an event pattern and can transform the event before delivery. One event may match several rules.

EventBridge Scheduler is the recommended service for one-time or recurring scheduled invocations. It supports cron/rate schedules, time zones, flexible windows, retries, retention limits, and SQS dead-letter queues. Its execution role must allow the target API.

Design operations events for duplicate delivery, retries, out-of-order arrival, and target failure. Use idempotent targets, least-privilege roles, DLQs, metrics, and alarms. Do not automate destructive remediation without scope validation and safety limits.

## 14. AWS Systems Manager foundations

Systems Manager centrally views and operates managed nodes across AWS, on-premises, and multicloud environments. A node normally needs SSM Agent, network connectivity to service endpoints, and an IAM instance profile or hybrid activation permissions.

If a node is not managed, check agent installation/running state, role permissions, DNS, proxy, VPC endpoints/internet egress, time synchronization, Region, and agent logs.

## 15. Systems Manager operational tools

- **Session Manager:** audited interactive access without opening inbound SSH/RDP; configure session logging and KMS options where required.
- **Run Command:** execute documents across managed nodes with controlled targets and concurrency.
- **Automation:** run multi-step maintenance/remediation runbooks with concurrency and error thresholds.
- **State Manager:** maintain desired node configuration on a schedule.
- **Patch Manager:** scan/install approved OS and supported application patches according to patch policies/baselines. AWS does not test every vendor patch for your application.
- **Inventory:** collect software and configuration metadata.
- **Fleet Manager:** view and manage nodes through a console experience.
- **Maintenance Windows:** schedule disruptive or routine operational tasks.
- **Parameter Store:** hierarchical configuration and `SecureString` values.
- **OpsCenter:** centralize operational work items and connect context with runbooks.

Start patching with inventory, grouping, test rings, approval rules, backups, maintenance windows, reboot expectations, health validation, and rollback/escalation. Patch Manager does not perform major OS-version upgrades.

## 16. OpsCenter and incident work items

OpsCenter stores **OpsItems** containing priority, status, related resources, alarm/event context, investigation data, and linked Automation runbooks. CloudWatch alarms and EventBridge events can create OpsItems automatically.

Deduplicate repeated signals, assign an owner, record timeline and decisions, and close an OpsItem only after verification. Integrate with the organisation's ticketing/on-call process rather than building a second unmanaged queue.

## 17. AWS Health and service status

The public AWS Service Health view reports broad service events. AWS Health provides account-specific events such as scheduled maintenance, resource impact, or required action. EventBridge can route AWS Health events to notifications and operational workflows.

Health events are one input, not proof that AWS is the cause. Correlate the event's Region, resources, start time, and status with workload telemetry. Maintain alternate communication paths for major incidents.

## 18. Service Quotas and capacity operations

Service Quotas displays many account/Region quotas and supports increase requests for adjustable quotas. Monitor utilisation before deployment. Quota exhaustion may look like application failure, scaling failure, or throttling.

Important categories include API rate limits, EC2/vCPU capacity, ENIs/IPs, load balancer targets, Lambda concurrency, EBS performance, database connections/storage, and logging limits. Not every limit appears in Service Quotas; check service documentation and error responses.

## 19. Trusted Advisor and Well-Architected reviews

AWS Trusted Advisor provides checks and recommendations in categories such as cost optimisation, performance, security, fault tolerance, and service limits; access depends on support plan and check. Treat recommendations as inputs requiring workload context.

Use the AWS Well-Architected Tool to review operational excellence, security, reliability, performance efficiency, cost optimisation, and sustainability. Track improvement items with owners and dates instead of treating the review as a certificate.

## 20. Incident response workflow

1. **Detect:** validate the signal and time window.
2. **Declare:** create incident, assign severity, commander, communications, and timeline.
3. **Triage:** identify user impact, scope, affected Regions/accounts/resources, and recent change.
4. **Contain:** reduce harm using the narrowest reversible action.
5. **Diagnose:** correlate metrics, logs, traces, CloudTrail, Config, deployments, and Health.
6. **Remediate:** execute reviewed runbook or safe manual change.
7. **Recover:** restore normal capacity/data/traffic and validate user journeys.
8. **Monitor:** watch for recurrence and secondary damage.
9. **Learn:** blameless post-incident review with corrective actions.

Preserve evidence. Record commands and decisions. Prefer reversible actions. Do not make several untracked changes at once.

## 21. Change and deployment operations

Every production change should define purpose, owner, risk, dependencies, validation, monitoring, rollback, and maintenance window. Deploy through version-controlled IaC and CI/CD with approvals appropriate to risk.

Use rolling, blue/green, or canary deployment patterns according to workload. Track deployment markers on dashboards. Verify business and technical signals after change. A successful pipeline only proves execution, not application health.

Detect configuration drift and emergency manual changes. After an emergency fix, reconcile the intended state in code.

## 22. Backup and recovery operations

Define RPO and RTO for every critical service. AWS Backup can centralize policies for supported resources, but application-consistent recovery may need coordinated runbooks.

- Protect backup vaults and IAM roles.
- Use independent account/Region copies where required.
- Monitor backup and copy failures.
- Retain required KMS keys and restore credentials.
- Test restore order, DNS, dependencies, and application validation.
- Record actual recovery time and data loss.

A green backup job is not proof of recoverability.

## 23. Cost-aware telemetry

Monitoring has ingestion, storage, query, API, custom-metric, high-resolution, trace, synthetic, data-event, and transfer costs. Control cost without destroying diagnostic value:

- Set log retention by data class.
- Avoid high-cardinality dimensions.
- Sample traces intentionally.
- Limit verbose logging outside short investigations.
- Scope CloudTrail data events to required resources.
- Query narrow time ranges and fields.
- Archive appropriately and prevent duplicated pipelines.
- Tag telemetry resources and set budgets/anomaly alerts.

## 24. Safe read-only CLI lab

```bash
aws sts get-caller-identity
aws configure list
aws cloudwatch describe-alarms --max-records 20
aws cloudwatch list-dashboards
aws logs describe-log-groups --query 'logGroups[].{Group:logGroupName,Retention:retentionInDays}' --output table
aws cloudtrail describe-trails
aws cloudtrail lookup-events --max-results 10
aws configservice describe-configuration-recorders
aws ssm describe-instance-information --max-results 10
aws ssm describe-automation-executions --max-results 10
aws events list-rules --limit 10
aws service-quotas list-services --max-results 10
```

These commands may be restricted by learner permissions. Confirm identity and Region. Do not run remediation or Run Command against production during study.

## 25. Interview quick review

Be ready to explain metrics versus logs versus traces; CloudWatch versus CloudTrail versus Config; management versus data events; trail versus Event history; alarm evaluation and missing data; Logs Insights versus metric filters versus subscriptions; EventBridge rules versus Scheduler; Session Manager versus Run Command; Automation versus State Manager; Patch Manager workflow; AWS Health; quota monitoring; and a complete incident lifecycle.

Strong answers name the user impact, signal, threshold, owner, response, evidence, rollback, validation, and cost.

## Official references

- [Amazon CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
- [AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)
- [CloudTrail Event history](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/how-cloudtrail-works.html)
- [AWS Config](https://docs.aws.amazon.com/config/latest/developerguide/WhatIsConfig.html)
- [AWS Systems Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html)
- [Systems Manager Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
- [Amazon EventBridge](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html)
- [Systems Manager OpsCenter](https://docs.aws.amazon.com/systems-manager/latest/userguide/OpsCenter.html)
