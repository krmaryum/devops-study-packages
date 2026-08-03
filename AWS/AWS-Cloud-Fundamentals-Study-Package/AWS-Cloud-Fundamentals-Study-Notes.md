# AWS Cloud Fundamentals — Study Notes

## 1. What cloud computing means

Cloud computing provides technology resources over a network when they are needed. Instead of buying enough hardware for the busiest possible day, an organisation can provision compute, storage, databases, and managed services on demand. Capacity can grow or shrink, teams can deploy globally, and many costs become usage based.

Important cloud ideas:

- **On demand:** provision resources without waiting for physical hardware.
- **Elasticity:** add or remove capacity as demand changes.
- **Scalability:** design a system to handle growth, vertically or horizontally.
- **Managed services:** AWS operates more of the underlying platform.
- **Measured usage:** charges depend on service, capacity, duration, requests, storage, and data transfer.
- **Automation:** infrastructure can be described and deployed through APIs and code.

Cloud does not automatically make a system secure, highly available, or inexpensive. Architecture, permissions, monitoring, and cost controls still matter.

## 2. Service models

- **IaaS:** the customer controls more of the stack. Amazon EC2 is the classic example; the customer manages the guest operating system and application.
- **PaaS or managed platform:** AWS manages more components. Examples include AWS Elastic Beanstalk and Amazon RDS.
- **SaaS:** the customer consumes a finished application. The provider manages nearly the whole technical stack.
- **Serverless:** the customer focuses on code or configuration while AWS provisions and scales the runtime. AWS Lambda is an example. Serverless still uses servers; they are abstracted from the customer.

The more managed a service is, the less infrastructure the customer operates, but the customer always remains responsible for data, identities, permissions, and secure configuration appropriate to the service.

[More information Click here.](./md/AWS-Service-Models-Study-Notes.md)

## 3. AWS global infrastructure

An **AWS Region** is a separate geographic area. Each Region contains multiple isolated **Availability Zones (AZs)** connected by low-latency links. An AZ consists of one or more data centres. **Edge locations** and regional edge caches place content and network services closer to users.

Choose a Region by considering compliance and data residency, latency, service availability, resilience requirements, and price. A VPC is Regional, but every subnet belongs to exactly one AZ. Deploying application instances across two or more AZs protects against an AZ failure. Multi-Region architecture can address larger disasters and global latency, but it adds cost and operational complexity.

[More information Click here.](./md/AWS-Regions-Availability-Zones-and-Edge-Locations-Study-Notes-Roman-Urdu.md)

## 4. Shared Responsibility Model

AWS is responsible for **security of the cloud**: physical facilities, hardware, networking, and the infrastructure that runs AWS services. The customer is responsible for **security in the cloud**: data, identities, access policies, configuration, encryption choices, and workloads.

Responsibility changes with the service. With EC2, the customer patches and hardens the guest OS. With RDS, AWS manages the database host and engine patching workflow, while the customer manages database users, network access, data, and selected configuration. Never assume a managed service removes the need for secure configuration.

## 5. Accounts, root user, and governance

The AWS account is a security and billing boundary. Protect the root user with MFA, do not create root access keys, and use it only for tasks that specifically require root. Human users should normally access AWS through federation and **IAM Identity Center**, receiving temporary credentials.

AWS Organizations can group accounts, consolidate billing, and apply **service control policies (SCPs)** as permission guardrails. An SCP limits what member accounts may allow; it does not grant permissions by itself. A multi-account structure separates production, development, security, and shared services, reducing blast radius.

Use consistent tags such as `Owner`, `Environment`, `Application`, and `CostCenter`. Tags help allocation, automation, and operations, but access-control tagging requires disciplined governance.

## 6. IAM fundamentals

AWS Identity and Access Management (IAM) controls authentication and authorisation.

- A **principal** is an identity that can make a request.
- An **IAM user** is a long-term identity inside one account; minimise its use.
- An **IAM role** is assumed and supplies temporary credentials.
- An **IAM policy** is a JSON document containing effects, actions, resources, and optional conditions.
- **Identity-based policies** attach to users, groups, or roles.
- **Resource-based policies** attach to resources such as S3 buckets.

Start with no access and grant only what is required: **least privilege**. An explicit `Deny` overrides an `Allow`. Use conditions to restrict Region, network, tags, MFA, or other context. Prefer roles for EC2, Lambda, CI/CD, and cross-account access; do not place long-term access keys in code, images, repositories, or instance user data. Review unused access and use IAM Access Analyzer to refine permissions.

## 7. VPC networking

An Amazon VPC is an isolated virtual network spanning a Region. Plan non-overlapping IPv4/IPv6 CIDR ranges before connecting networks.

- A **subnet** is an IP range in one AZ.
- A **route table** determines where traffic goes. Every subnet is associated with one route table, and the most specific matching route wins.
- An **internet gateway (IGW)** connects a VPC to the internet. A public subnet normally has a route to an IGW; an instance also needs a public IPv4 address or IPv6 connectivity and permitting security controls.
- A **NAT gateway** lets IPv4 resources in private subnets initiate internet access without accepting unsolicited inbound internet connections. Deploy per AZ for stronger resilience and consider its hourly/data-processing cost.
- A **VPC endpoint** privately reaches supported AWS services and can reduce NAT dependence.
- A **security group** is a stateful allow-only firewall attached to an elastic network interface.
- A **network ACL** is a stateless subnet filter with ordered allow and deny rules.

DNS, routes, security groups, NACLs, and the application listener must all agree for a connection to work.

## 8. Compute with EC2

An EC2 instance is a virtual server. An **AMI** defines its starting OS and software; the **instance type** defines compute, memory, networking, and other hardware capabilities. **User data** can bootstrap a new instance, but it must not contain secrets.

Amazon EBS provides persistent block volumes. Instance store is temporary storage tied to the host lifecycle. Use an IAM instance role for AWS API access and IMDSv2 for instance metadata. Place replaceable instances behind an Elastic Load Balancer and in an Auto Scaling group. Keep configuration reproducible so unhealthy instances can be replaced rather than manually repaired.

## 9. Storage

**Amazon S3** is Regional object storage. Data is stored as objects inside buckets and identified by keys. Important controls include Block Public Access, bucket policies, encryption, versioning, lifecycle rules, replication, and Object Lock. Choose a storage class according to access frequency and retrieval needs.

**Amazon EBS** is block storage commonly attached to EC2. A volume is created in one AZ; snapshots are stored regionally and can create volumes in other AZs.

**Amazon EFS** is a managed shared NFS file system that Linux instances can mount concurrently. Use S3 for objects, EBS for block-device semantics, and EFS when workloads need a shared filesystem.

## 10. Databases and caching

Amazon RDS manages relational engines. **Multi-AZ** deployment improves availability and failover; it is not primarily a read-scaling feature. **Read replicas** serve read traffic and can support disaster-recovery patterns. Amazon Aurora is a cloud-optimised relational database compatible with MySQL or PostgreSQL.

Amazon DynamoDB is a managed serverless NoSQL key-value and document database. Model access patterns and partition keys carefully. Amazon ElastiCache provides managed Redis/Valkey or Memcached caching to reduce database load and latency. Database choice should follow data relationships, transaction needs, access patterns, scale, and operational requirements—not popularity.

## 11. Load balancing and scaling

An Application Load Balancer (ALB) routes HTTP/HTTPS by host, path, headers, and other Layer 7 rules. A Network Load Balancer (NLB) handles high-performance Layer 4 traffic. Targets are registered in target groups and health checks prevent routing to unhealthy targets.

An EC2 Auto Scaling group maintains desired capacity between minimum and maximum values. Scaling policies respond to metrics or schedules. Availability comes from distributing healthy targets across AZs; autoscaling alone does not fix stateful applications or slow startup.

## 12. DNS, delivery, and edge security

Amazon Route 53 provides DNS, domain registration, and health-check-based routing. Amazon CloudFront caches content at edge locations, reduces latency, and can protect origins. AWS Certificate Manager provisions and manages supported TLS certificates. AWS WAF filters web requests, while AWS Shield provides DDoS protection capabilities.

## 13. Serverless and integration

- **AWS Lambda:** runs event-driven code without managing servers; design for time limits, concurrency, retries, and idempotency.
- **Amazon API Gateway:** publishes and protects APIs.
- **Amazon SQS:** durable message queues that decouple producers and consumers.
- **Amazon SNS:** push-based publish/subscribe fan-out.
- **Amazon EventBridge:** routes events between services and applications.
- **AWS Step Functions:** coordinates multi-step workflows with explicit state and retries.

Queues absorb traffic spikes, but consumers must handle duplicate delivery and failed messages. Configure dead-letter queues where appropriate.

## 14. Containers on AWS

Amazon ECR stores container images. Amazon ECS is AWS-native container orchestration. Amazon EKS provides managed Kubernetes control planes. AWS Fargate supplies serverless compute for supported ECS and EKS workloads. Containers do not eliminate the need to patch images, scan dependencies, limit permissions, and protect secrets.

## 15. Observability, operations, and security services

- **Amazon CloudWatch:** metrics, logs, dashboards, alarms, and application observability.
- **AWS CloudTrail:** records account activity and API events for auditing.
- **AWS Config:** tracks resource configuration and evaluates compliance rules.
- **AWS Systems Manager:** inventory, patching, automation, Parameter Store, and Session Manager.
- **Amazon GuardDuty:** managed threat detection from AWS data sources.
- **AWS Security Hub:** aggregates and prioritises security findings.
- **Amazon Inspector:** vulnerability management for supported workloads.
- **Amazon Macie:** discovers sensitive data in S3.

Use AWS KMS to control encryption keys, Secrets Manager to store and rotate secrets, TLS for data in transit, and tested backups for recovery. Logging is only useful when retained, protected, queried, and connected to actionable alarms.

## 16. Well-Architected Framework

AWS evaluates architectures using six pillars:

1. Operational Excellence
2. Security
3. Reliability
4. Performance Efficiency
5. Cost Optimization
6. Sustainability

Trade-offs are normal. A review should document risks and improve the workload continuously instead of treating architecture as a one-time exercise.

## 17. Resilience and disaster recovery

High availability reduces downtime; fault tolerance aims to continue through failures with minimal interruption. Avoid single points of failure, use multiple AZs, automate replacement, and test restoration.

**RTO** is the target time to restore service. **RPO** is the acceptable amount of data loss measured in time. Common multi-Region strategies progress in cost and readiness from backup and restore, to pilot light, warm standby, and active-active/multi-site. Select a strategy from business requirements, not guesswork.

## 18. Pricing and cost control

On-Demand compute offers flexibility. Savings Plans or reservations trade commitment for lower eligible usage prices. Spot capacity can be heavily discounted but may be interrupted, so use it for fault-tolerant workloads. Data transfer, NAT gateways, idle resources, logs, snapshots, and oversized instances can create unexpected charges.

Set AWS Budgets alerts, use Cost Explorer, apply cost-allocation tags, rightsize resources, schedule non-production systems, use S3 lifecycle policies, and delete unused assets. A Free Tier is not a guarantee of a zero bill; service limits and offer terms matter.

## 19. Infrastructure as Code

AWS CloudFormation and Terraform describe infrastructure in version-controlled files. Review plans, use CI/CD checks, restrict deployment roles, separate environments, and detect drift. The AWS CLI and SDKs are useful for operations, but repeatable production changes should be automated and auditable.

## 20. Safe starter lab

Use a learner account or sandbox. Configure IAM Identity Center or temporary credentials, choose an explicit Region, and create a budget alert before billable resources.

```bash
aws sts get-caller-identity
aws configure list
aws ec2 describe-regions --query 'Regions[].RegionName' --output table
aws ec2 describe-vpcs --query 'Vpcs[].{Vpc:VpcId,CIDR:CidrBlock}' --output table
aws s3api list-buckets --query 'Buckets[].Name' --output table
aws cloudwatch list-metrics --max-items 5
```

These are read-oriented discovery commands. Confirm the identity and Region before every change. Never use root credentials or commit keys to Git.

## 21. Troubleshooting order

1. Confirm the caller identity, account, Region, and selected resource.
2. Read the exact API error and check IAM policy, resource policy, SCP, permission boundary, and KMS permissions.
3. For network problems, verify DNS, route table, IGW/NAT/endpoint, security groups, NACLs, and return path.
4. Check target health, OS firewall, listening port, application configuration, and dependencies.
5. Inspect CloudWatch metrics/logs, CloudTrail events, and recent changes.
6. Fix the cause through code, verify the outcome, and document the incident.

## 22. Interview quick review

Be able to explain Region versus AZ, VPC versus subnet, security group versus NACL, public versus private subnet, role versus user, S3 versus EBS versus EFS, Multi-AZ versus read replica, CloudWatch versus CloudTrail versus Config, ALB versus NLB, and high availability versus disaster recovery. Strong answers include the reason for a choice, its failure mode, security boundary, and cost impact.

## Official references

- [AWS Global Infrastructure](https://aws.amazon.com/about-aws/global-infrastructure/)
- [AWS Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)
- [IAM security best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [VPC and subnet basics](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-subnet-basics.html)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [AWS Cost Management](https://docs.aws.amazon.com/cost-management/latest/userguide/what-is-costmanagement.html)
