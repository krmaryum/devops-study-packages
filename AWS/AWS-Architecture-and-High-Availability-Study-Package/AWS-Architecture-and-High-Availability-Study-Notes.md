# AWS Architecture and High Availability Study Notes

## 1. Architecture, availability, and reliability

**Architecture** is the structure of components, responsibilities, relationships, data flows, and operational controls used to meet business requirements.

**Availability** is the percentage of time a workload is usable as intended. **Reliability** is broader: the workload performs its intended function correctly and consistently throughout its lifecycle, handles changes, detects failures, heals, and recovers.

High availability does not mean zero downtime. It means eliminating unacceptable single points of failure and meeting a defined service objective through redundancy, isolation, automation, and tested recovery.

Availability must be measured from the user's perspective. A server can be running while login, checkout, DNS, authentication, or a critical dependency is failing.

## 2. AWS Well-Architected Framework

The six pillars are:

1. Operational Excellence
2. Security
3. Reliability
4. Performance Efficiency
5. Cost Optimization
6. Sustainability

Reliability guidance is organized around four areas:

- **Foundations:** service quotas, account structure, networking, and capacity support the design.
- **Workload architecture:** components and interactions prevent or contain failures.
- **Change management:** demand and deployments are monitored, automated, tested, and reversible.
- **Failure management:** failures are detected, isolated, healed, backed up, and recovered through tested procedures.

Architecture is a trade-off. Higher availability normally increases cost and operational complexity. Spend reliability budget where business impact justifies it.

## 3. Requirements before services

Start with:

- critical user journeys and business impact
- availability target or SLO
- peak and failure-mode capacity
- data classification, integrity, residency, and consistency
- latency and geographic-user requirements
- dependency inventory and ownership
- Recovery Time Objective (RTO)
- Recovery Point Objective (RPO)
- regulatory and audit requirements
- budget and operational maturity

An architecture diagram without these requirements is only a component drawing.

## 4. Failure domains: Region, AZ, and resource

An AWS **Region** is a separate geographic area designed for isolation from other Regions. Most resources are regional and are not automatically copied to another Region.

An **Availability Zone (AZ)** is an isolated location inside a Region, consisting of one or more discrete data centers with independent facilities. AZs in a Region are connected by high-bandwidth, low-latency, redundant networking.

Resources have scope:

- **Global:** IAM, Route 53, CloudFront control characteristics, and other service-specific global resources
- **Regional:** VPC, Application Load Balancer, Auto Scaling group, Lambda function, DynamoDB table
- **Zonal:** subnet, EC2 instance, EBS volume, NAT gateway

Confirm the exact scope for each service. A regional service may use multiple AZs internally, but the workload configuration can still create a single point of failure.

Use AZ IDs for cross-account physical-AZ coordination. AZ letter names historically may map differently between some accounts.

## 5. Multi-AZ three-tier architecture

```text
Users
  -> Route 53
  -> CloudFront + AWS WAF
  -> internet-facing ALB in public subnets across AZ-A/AZ-B
  -> stateless app instances/tasks in private subnets across AZ-A/AZ-B
  -> Multi-AZ database / regional managed data service
```

Supporting services:

- one NAT gateway per AZ for zonal egress resilience where NAT is required
- VPC endpoints for private access to supported AWS services
- S3 for durable objects and static assets
- ElastiCache replication group across AZs where caching is required
- SQS/EventBridge for loose coupling and burst buffering
- CloudWatch, CloudTrail, Config, alarms, logs, traces, and notifications

Do not put an application server in a public subnet merely because it needs outbound updates. Public/private is primarily a routing decision; security groups and IAM still matter.

## 6. Elastic Load Balancing

A load balancer accepts client traffic and sends it to healthy registered targets.

- **Application Load Balancer (ALB):** Layer 7 HTTP/HTTPS; host/path/header routing, redirects, target groups, WebSocket, authentication integrations.
- **Network Load Balancer (NLB):** Layer 4 TCP/UDP/TLS; very high performance, static IP-related needs, source-IP preservation characteristics.
- **Gateway Load Balancer (GWLB):** deploy and scale virtual network appliances.

Important terms:

- listener: protocol and port that accepts traffic
- rule: condition and action for Layer 7 routing
- target group: backend target set plus health-check configuration
- health check: determines whether a target should receive traffic

Enable multiple AZs and maintain healthy capacity in each. For ALB, at least two AZs are required and cross-zone load balancing is enabled at the load-balancer level. A health endpoint should validate the application's ability to serve—not only return a hard-coded `200` while dependencies are broken.

Separate **liveness** from **readiness**. Liveness asks whether the process should be restarted. Readiness asks whether it should receive traffic.

## 7. Auto Scaling and self-healing

An Auto Scaling group (ASG) maintains desired EC2 capacity, replaces unhealthy instances, and balances instances across selected AZs.

Key settings:

- launch template with immutable versioned configuration
- minimum, desired, and maximum capacity
- multiple AZ subnets
- health-check type and grace period
- target-tracking, step, scheduled, or predictive policies
- instance refresh and warm-up
- termination policy and scale-in protection where required
- mixed instances and purchase options only when interruption risk is designed for

Scale on a metric connected to load: ALB requests per target, queue depth per worker, latency, or domain-specific demand. CPU alone may not represent capacity.

Design **failure-mode capacity**. If two AZs normally hold 50% each, the surviving AZ must absorb 100% or the system must gracefully shed load. Do not fill every AZ to its maximum during normal operation.

## 8. Stateless compute and session design

Stateless application nodes can be replaced or scaled without losing user state.

- Store sessions in a durable shared system or use validated self-contained tokens.
- Store files in S3/EFS as appropriate, not on an instance's ephemeral disk.
- Discover services through stable endpoints, not hard-coded instance IPs.
- Use queues for background work and make handlers idempotent.
- Avoid sticky sessions unless necessary; they can concentrate load and complicate failover.
- Make startup automated and repeatable using images, containers, user data, or configuration management.

Immutable deployment reduces configuration drift: replace instances/tasks with a tested version rather than manually changing long-running hosts.

## 9. Network availability

Use at least two AZs for critical tiers. Create public and private subnets per AZ. Route each private subnet to a NAT gateway in the same AZ when resilient internet egress is required; a single NAT gateway is a zonal dependency and can also create cross-AZ data paths.

Use VPC endpoints to reduce dependency on NAT/internet paths for supported services. Keep route tables, security groups, NACLs, DNS, IP-address capacity, transit connectivity, Direct Connect/VPN, and firewall appliances in the dependency map.

For hybrid critical connectivity, use redundant devices, tunnels, locations, and provider paths. Direct Connect alone is not automatically redundant; follow the required resiliency model and keep a tested failover path.

## 10. Database high availability

### Amazon RDS Multi-AZ

A Multi-AZ DB instance deployment maintains a synchronous standby in another AZ. RDS can automatically fail over and updates the database DNS endpoint. Existing connections must reconnect, and clients must not cache DNS indefinitely.

The standby of a traditional Multi-AZ DB instance is for availability, not read scaling. Use read replicas or an appropriate Multi-AZ DB cluster/read endpoint for read scaling. A read replica is not the same as a synchronous HA standby.

### Amazon Aurora

Aurora separates compute from a distributed storage volume replicated across AZs. Deploy reader instances in multiple AZs, use the writer and reader endpoints correctly, and test failover and client retry behaviour. An Aurora Global Database supports cross-Region use cases but still requires promotion, routing, consistency, and application recovery planning.

### DynamoDB

DynamoDB is a regional service designed for multi-AZ resilience. Use good partition keys, on-demand or properly scaled provisioned capacity, point-in-time recovery, backups, and alarms. DynamoDB global tables provide managed multi-Region, multi-active replication. Conflict, consistency, application routing, and regional dependency design still matter.

### ElastiCache

Use replication groups, replicas in other AZs, automatic failover where supported, and cluster-aware clients. A cache should normally be rebuildable. If losing cache data breaks the application, it has become a database and needs corresponding durability design.

## 11. Storage and replication

### Amazon S3

S3 stores data redundantly across multiple AZs by default for regional durability and availability. Enable versioning, appropriate encryption, lifecycle controls, Object Lock where required, and backups for recovery requirements.

S3 Cross-Region Replication (CRR) asynchronously copies eligible objects to another Region. Replication is not a replacement for backup: deletion or corruption may replicate depending on configuration, and existing objects need Batch Replication if not covered by live rules.

### Amazon EBS

EBS volumes are zonal. Use snapshots for durable backup and recovery; restore or copy snapshots where needed. An EC2 instance across another AZ cannot simply attach the original zonal EBS volume.

### Amazon EFS

Regional EFS file systems provide multi-AZ access. One Zone storage classes trade availability for cost and should be chosen intentionally.

## 12. DNS, global routing, and edge resilience

Route 53 routing policies include simple, weighted, latency, failover, geolocation, geoproximity, IP-based, and multivalue answer routing.

- **Failover:** active/passive primary and secondary records.
- **Weighted:** split traffic, gradual migration, or active/active with health evaluation.
- **Latency:** send users toward the Region offering lowest measured latency.

DNS failover is not instant. Resolver and client caching, TTL, health-check interval, failure threshold, application warm-up, and dependency readiness affect recovery time.

A health check must represent the complete path required to serve users. A false-positive health check sends users to a broken system; a false negative may remove healthy capacity.

CloudFront caches content at edge locations, reducing origin load and latency. Origin groups can fail `GET`, `HEAD`, and configured `OPTIONS` requests from a primary to a secondary origin for selected failure status codes. Do not assume the same failover for state-changing `POST` or `PUT` requests.

AWS Global Accelerator is useful for static anycast IPs and health-based traffic movement over the AWS global network for supported endpoints.

## 13. Loose coupling and distributed-system resilience

A chain of synchronous hard dependencies multiplies failure probability and latency. Use asynchronous queues/events when the business operation does not require immediate completion.

Core patterns:

- timeouts shorter than the caller's remaining deadline
- bounded retries with exponential backoff and jitter
- idempotency for mutating operations
- circuit breakers for unhealthy dependencies
- queues for buffering, with finite limits and DLQs
- bulkheads to isolate customers, tenants, cells, queues, or capacity
- load shedding and graceful degradation
- caching of safe fallback data
- static stability: continue operating without requiring immediate creation of new resources

Retries multiply across layers. Choose one retry owner and limit the retry budget.

## 14. Backups versus high availability

High availability handles component failure with redundant operational capacity. Backup protects recoverable historical data from deletion, corruption, ransomware, or operator error. Replication creates another current copy and may copy bad changes.

Good backup design includes:

- inventory of data and configuration that must be protected
- automated schedules and retention aligned to RPO/compliance
- separate accounts/Regions or vault controls where appropriate
- encryption and tightly controlled restore permissions
- immutability or vault lock for required protection
- monitoring of job failures and recovery-point age
- documented, regularly tested restoration
- full application recovery verification, not only a successful restore API call

## 15. RTO, RPO, and availability

- **RTO:** maximum acceptable time between service interruption and restoration.
- **RPO:** maximum acceptable data-loss window measured from the last usable recovery point to the incident.

Example: RTO 1 hour and RPO 15 minutes means service must return within one hour and no more than roughly 15 minutes of committed data may be lost, assuming the recovery design and incident conditions meet the target.

RTO and RPO are business requirements, not values chosen because a service offers them. Define them per workload or user journey. Dependencies must meet compatible objectives.

Availability is an ongoing measure; disaster recovery concerns recovery from a major one-time event. They overlap but are not identical.

## 16. Disaster-recovery strategies

### Backup and restore

Infrastructure is recreated and data restored after disaster. Lowest steady-state cost, longest RTO, and RPO depends on backup frequency. Automate IaC, account bootstrap, restoration, and validation.

### Pilot light

Critical data and core services remain ready in the recovery Region, while most application capacity is off or minimal. During recovery, scale the application and switch traffic. Faster than restore-only but requires continual data replication and configuration control.

### Warm standby

A complete but reduced-capacity environment runs in the recovery Region. During failure, scale it and route users. Faster RTO than pilot light, with higher steady-state cost. The reduced stack must be continuously patched, tested, and able to scale under impaired conditions.

### Multi-site active/active

Multiple Regions actively serve traffic. Offers the potential for the shortest RTO and very low RPO, but has the highest cost and complexity. It requires multi-Region data design, conflict handling, global routing, deployment coordination, dependency isolation, and operational maturity.

Do not select a strategy by name alone. Prove that its measured recovery meets the required RTO/RPO.

## 17. Multi-Region design questions

Before declaring a workload multi-Region ready, answer:

- Which service is authoritative for writes?
- Is the design active/passive or active/active?
- How is data replicated and what is the observed lag?
- How are write conflicts prevented or resolved?
- What triggers failover, and who has authority to start it?
- How does traffic move, and what TTL/caching delays exist?
- Are certificates, secrets, keys, quotas, images, dependencies, and configuration ready?
- Can the recovery Region handle full load without provisioning new capacity?
- How is failback performed without losing data?
- How will operators know recovery is complete from the user's perspective?

Multi-Region architecture can introduce new failure modes. Use it only when requirements justify the operational complexity.

## 18. Deployment and change safety

Many outages are change-related. Use version control, IaC, peer review, automated tests, security checks, change sets, immutable artifacts, progressive deployments, health gates, and automatic rollback.

Keep backward compatibility during rolling or multi-Region deployment. Use expand-and-contract database migrations. A rollback that restores old code may fail if the database schema or external side effects are irreversible.

Protect the control plane: deployment pipelines, artifact stores, repositories, KMS keys, IAM roles, DNS configuration, and break-glass access must also be available and recoverable.

## 19. Observability and recovery automation

Monitor:

- end-to-end SLI/SLO and critical user journey
- traffic, errors, latency, and saturation
- healthy targets and capacity by AZ
- ASG desired/in-service/pending/terminating instances
- database connections, replication lag, failover events, storage, and query latency
- queue depth and oldest-message age
- DNS/endpoint health and synthetic probes from multiple locations
- backup success, recovery-point age, and restore-test results
- quotas and regional capacity dependencies

Automation should be bounded and reversible. A bad health signal can cause a damaging automatic failover. Use composite evidence, fail-safe defaults, stabilization periods, and clear operator controls.

## 20. Testing reliability

Do not wait for a real outage.

- Reboot or fail over RDS in a controlled test.
- terminate an application instance and verify replacement
- stop traffic to one AZ and confirm surviving capacity
- inject latency, errors, and dependency timeouts
- restore data into an isolated environment and validate it
- run a regional DR exercise and measure actual RTO/RPO
- test failback, not only failover
- conduct game days with communication and decision roles

AWS Fault Injection Service can help run controlled experiments. Define a stop condition and limit blast radius.

## 21. Common architecture mistakes

- two instances in one AZ presented as highly available
- multi-AZ compute with a single-AZ database, NAT gateway, or firewall
- health check that tests only a static page
- no spare capacity after losing an AZ
- read replica mistaken for automatic synchronous HA standby
- replica mistaken for backup
- Route 53 failover assumed to be immediate
- cross-Region data copied but IAM, KMS, secrets, quotas, or dependencies missing
- manual disaster recovery with an untested document
- active/active chosen without conflict and consistency design
- automatic retry at every layer
- successful backup jobs with no restore tests

## 22. Architecture review checklist

- Business SLO, RTO, and RPO are approved.
- Every component's regional/zonal/global scope is known.
- Single points of failure are documented or removed.
- Capacity survives the intended failure domain.
- Health checks test real readiness and user outcomes.
- State is externalized and data consistency is understood.
- Timeout, retry, idempotency, queue, and DLQ behaviour is defined.
- Backups are secure, monitored, and restoration-tested.
- Deployment and database changes are reversible or compensatable.
- DNS, certificates, IAM, KMS, secrets, quotas, and dependencies exist at recovery location.
- Failover and failback are automated where safe and rehearsed regularly.
- Cost and operational complexity match business value.

## 23. Interview distinctions

- Region is a geographic isolation boundary; AZ is an isolated location inside a Region.
- Multi-AZ targets local availability; multi-Region targets regional disaster recovery or global service.
- ALB distributes traffic; ASG maintains and scales healthy compute capacity.
- RDS Multi-AZ standby improves availability; a read replica primarily serves scaling/replication use cases.
- RTO measures acceptable restoration time; RPO measures acceptable data-loss window.
- Backup restores history; replication maintains another current copy.
- Active/passive keeps a secondary path; active/active serves from multiple sites.
- High availability is not proven until failure behaviour is tested.

## 24. Practice tasks

1. Design a two-AZ web application and identify every zonal dependency.
2. Calculate the capacity required to survive loss of one AZ at peak traffic.
3. Compare RDS Multi-AZ, read replicas, Aurora replicas, and DynamoDB global tables.
4. Choose DR strategies for workloads with RTO/RPO of 24h/24h, 4h/1h, 30m/5m, and near-zero.
5. Write a Route 53 active/passive failover runbook including TTL, health, data, and failback.
6. Plan a game day that removes one AZ while preserving user service and evidence.

## 25. Final mental model

```text
Business requirement
  -> availability + RTO + RPO
  -> identify failure domains and dependencies
  -> isolate + duplicate critical capability
  -> detect real user-impacting failure
  -> reroute / replace / restore automatically where safe
  -> verify data and user journey
  -> rehearse failover and failback
  -> learn and improve
```

Reliable architecture is not the number of AWS icons in a diagram. It is the tested ability to keep serving—or recover within an agreed time—when components, zones, Regions, dependencies, people, and changes fail.
