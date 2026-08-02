# AWS Monitoring and Operations — Roman Urdu Study Notes

## 1. Operations ka continuous loop

Cloud operations deployed workload ko reliable, secure, performant aur cost-effective rakhta hai:

**Understand → Observe → Detect → Triage → Contain → Remediate → Recover → Learn → Improve**

Service owner, criticality, dependencies, escalation, support hours aur recovery targets incident se pehle define karein. Dashboard owner ke baghair aur alarm response ke baghair useful operation nahi.

## 2. Observability signals

- **Metrics:** numeric time-series, jaise latency, CPU, errors, queue depth.
- **Logs:** timestamp ke sath detailed records.
- **Traces:** distributed request ka path aur timings.
- **Events:** discrete state change, jaise instance stop.
- **Profiles:** code resource usage samples.

Signals mein account, Region, environment, service, version, resource aur correlation ID useful hain. Secrets/customer data ko labels ya logs mein na rakhein.

## 3. SLI aur SLO

SLI service behaviour ki measurement hai, jaise success ratio ya p95 latency. SLO us indicator ka target hai. Error budget tolerated unreliability ko represent karta hai.

User-visible symptoms—availability, errors, latency, correctness—par primary alert karein. CPU supporting signal hai. Latency ke liye average ke sath percentiles dekhein, kyunke average slow users chhupa sakta hai.

## 4. CloudWatch metrics

Metric namespace, name aur exact dimensions se identify hota hai. AWS services bohat se metrics automatically publish karti hain. Custom metrics app, CloudWatch agent, embedded metric format ya OpenTelemetry se aa sakte hain.

- Rate, count, latency, error aur saturation record karein.
- Request ID jaise unbounded high-cardinality dimensions avoid karein.
- Correct period/statistic select karein.
- Metric math se ratios banayein.
- Quotas aur downstream capacity monitor karein.

High-resolution aur custom metrics ki cost samjhein.

## 5. CloudWatch alarms

Alarm states `OK`, `ALARM`, aur `INSUFFICIENT_DATA` hain. Evaluation periods aur datapoints-to-alarm decide karte hain kitne points breach hone chahiye. Missing data treatment deliberately configure karein.

Alarm SNS notify, ASG scale, OpsItem create ya supported action invoke kar sakta hai. Composite alarms multiple alarms combine karke noise reduce karte hain.

Har alarm mein impact, severity, owner, dashboard/log query, runbook aur safe action ho. Alarm delivery test karein.

## 6. Dashboards aur centralized monitoring

Dashboard ko user journey se infrastructure tak arrange karein:

1. SLO/customer symptoms.
2. Traffic/business transactions.
3. App health/deployments.
4. Dependencies/saturation.
5. Recent events/incidents.

CloudWatch cross-account observability monitoring account mein source accounts ke metrics, logs aur traces centralize kar sakta hai. Least privilege phir bhi maintain karein.

## 7. CloudWatch Logs

Log group workload/function ko aur log stream source ko represent kar sakta hai. Retention explicitly set karein.

- Logs Insights interactive queries.
- Metric filter logs se numeric signal/pattern banata hai.
- Subscription filter logs ko near-real-time destination par route karta hai.
- Anomaly detection unusual patterns find karta hai.

Structured JSON logs mein timestamp, severity, service, version, request ID, operation, result aur duration rakhein. Secrets redact karein. Logs Insights scanned data ki cost ko monitor karein.

## 8. CloudWatch agent

EC2 basic metrics guest memory aur filesystem usage nahi dete. CloudWatch agent OS metrics, logs, traces, processes aur custom measurements collect kar sakta hai. Agent config centrally deploy karein aur agent health monitor karein. Least-privilege IAM role use karein.

## 9. Distributed observability

Application Signals, X-Ray/OpenTelemetry request path, latency aur dependencies show karte hain. Container Insights containers, Lambda Insights functions, Synthetics canaries scheduled endpoint tests aur RUM real browser experience observe karta hai.

Trace sampling volume/cost control karti hai. Correlation context services aur queues ke across propagate karein.

## 10. AWS CloudTrail

CloudTrail AWS API/account activity record karta hai: kis ne, kya API, kab, kahan se aur kis resource par call ki.

- Management events: control-plane changes.
- Data events: S3 object/Lambda invocation jaise high-volume operations.
- Network activity events: supported network access events.
- Insights: unusual management activity where configured.

Event history current Region ke last 90 days ke management events deta hai. Ongoing record ke liye protected S3 destination wala multi-Region trail, aur multi-account ke liye organisation trail use karein. Log validation, encryption, retention aur logging-change alerts enable karein.

Current note: AWS docs ke mutabiq CloudTrail Lake ne **May 31, 2026** ke baad new customers accept karna band kiya; existing users continue kar sakte hain. New design mein current availability verify karein.

## 11. AWS Config

AWS Config supported resource configuration aur relationships ka history record karta hai.

- Config rules compliance evaluate karti hain.
- Conformance pack rules/remediation ka bundle hai.
- Aggregator multi-account/Region view deta hai.
- Advanced query current configuration search karti hai.
- Remediation Systems Manager Automation call kar sakti hai.

Config primarily detective hai; noncompliance original change ko automatically block nahi karta. Recording scope aur har required Region ki recorder/delivery health monitor karein.

## 12. CloudWatch, CloudTrail aur Config difference

| Sawal | Service |
|---|---|
| CPU, latency, errors, logs? | CloudWatch |
| Security group kis ne change kiya? | CloudTrail |
| SG config kya thi aur compliant thi? | AWS Config |

Incident mein aksar teenon use hote hain.

## 13. EventBridge

EventBridge event bus sources ke events ko rules ke zariye targets tak route karta hai. Ek event multiple rules match kar sakta hai.

Scheduled invocation ke liye EventBridge Scheduler recommended hai. Cron/rate, one-time schedule, timezone, flexible window, retries aur SQS DLQ support karta hai. Execution role ko target API permission chahiye.

Targets ko duplicate/out-of-order events aur retries safely handle karne chahiye. Destructive automation se pehle scope aur safety validate karein.

## 14. Systems Manager foundation

Systems Manager AWS, on-premises aur multicloud managed nodes operate karta hai. Node ko SSM Agent, correct IAM permissions aur service endpoint network connectivity chahiye.

Node managed na ho to agent, role, DNS, proxy, VPC endpoint/internet egress, clock, Region aur agent logs check karein.

## 15. Systems Manager tools

- **Session Manager:** inbound SSH/RDP ke baghair audited interactive session.
- **Run Command:** nodes par document/command controlled scale par run.
- **Automation:** multi-step runbooks with concurrency/error limits.
- **State Manager:** desired configuration maintain karta hai.
- **Patch Manager:** approved patches scan/install karta hai.
- **Inventory:** software/config metadata collect karta hai.
- **Fleet Manager:** node management UI.
- **Maintenance Windows:** scheduled operations.
- **Parameter Store:** configuration aur SecureString.
- **OpsCenter:** operational work items aur runbooks.

Patch workflow mein inventory, test rings, approvals, backups, maintenance window, reboot aur health validation rakhein. Patch Manager major OS upgrade tool nahi.

## 16. OpsCenter

OpsItem priority, status, resource, alarm/event context aur linked runbook rakhta hai. CloudWatch alarm ya EventBridge event automatic OpsItem create kar sakta hai.

Duplicates ko deduplicate, owner assign, timeline/decisions record aur verification ke baad close karein. Existing ticketing/on-call process ke sath integrate karein.

## 17. AWS Health

Public Service Health broad AWS events show karta hai. AWS Health account-specific scheduled maintenance, impacted resources aur required action deta hai. EventBridge Health events ko notifications/workflows tak route kar sakta hai.

Health event ko workload telemetry ke sath correlate karein; har problem ko foran AWS outage assume na karein.

## 18. Service Quotas

Quota exhaustion scaling failure, throttling ya app error lag sakta hai. EC2 vCPU, ENIs/IPs, targets, Lambda concurrency, EBS performance, DB connections aur API rates monitor karein. Increase request deployment se pehle karein. Har service limit Service Quotas console mein zaroori nahi dikhai deta.

## 19. Trusted Advisor aur Well-Architected

Trusted Advisor cost, performance, security, fault tolerance aur service limits ki checks/recommendations deta hai; access support plan/check par depend karta hai. Recommendation ko workload context ke sath review karein.

Well-Architected Tool six pillars review karta hai. Improvement item ka owner aur due date ho.

## 20. Incident response

1. Detect: signal verify.
2. Declare: severity, commander, communication aur timeline.
3. Triage: user impact, scope, recent changes.
4. Contain: narrow reversible action.
5. Diagnose: metrics, logs, traces, CloudTrail, Config, Health.
6. Remediate: reviewed runbook/change.
7. Recover: traffic/data/capacity restore aur user journey validate.
8. Monitor: recurrence check.
9. Learn: blameless review aur assigned actions.

Evidence preserve karein aur ek waqt mein multiple untracked changes na karein.

## 21. Change operations

Production change ka purpose, owner, risk, dependency, validation, monitoring, rollback aur window documented ho. IaC/CI-CD use karein. Rolling, blue/green ya canary pattern risk ke mutabiq choose karein. Dashboard par deployment markers show karein. Emergency manual fix ko baad mein code mein reconcile karein.

## 22. Backup operations

Har critical service ke RPO/RTO define karein. Backup vault aur roles protect karein, failures alert karein, KMS keys/credentials retain karein aur full restore order test karein. Green backup job recoverability ka proof nahi.

## 23. Monitoring cost

Logs, custom metrics, high resolution, traces, canaries, CloudTrail data events aur queries ki cost hoti hai.

- Retention data class ke mutabiq.
- High-cardinality dimensions avoid.
- Traces sample.
- Temporary verbose logging band karein.
- Data events exact resources tak scope karein.
- Query time range narrow rakhein.
- Duplicate telemetry pipelines avoid karein.

## 24. Safe read-only lab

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

Identity aur Region confirm karein. Study ke dauran production Run Command ya remediation execute na karein.

## Official references

- [Amazon CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
- [AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)
- [AWS Config](https://docs.aws.amazon.com/config/latest/developerguide/WhatIsConfig.html)
- [AWS Systems Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html)
- [Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
- [Amazon EventBridge](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html)
- [OpsCenter](https://docs.aws.amazon.com/systems-manager/latest/userguide/OpsCenter.html)
