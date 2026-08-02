# AWS Compute, Storage and Databases — Study Notes

## 1. Select from workload requirements

AWS offers several ways to run code and store data. Start with requirements rather than a favourite service.

For compute, ask: operating-system control, runtime length, scaling pattern, startup time, architecture, state, licensing, GPU needs, and operational responsibility. For storage, ask: object, block, or file semantics; latency; sharing; durability; capacity; lifecycle; and recovery. For databases, ask: relationships, transactions, query patterns, consistency, throughput, latency, scale, availability, and operational skills.

A managed service reduces some operational work but does not remove customer responsibility for data, identity, network access, schema, application behaviour, monitoring, backup choices, and cost.

## 2. EC2 fundamentals

Amazon EC2 provides virtual servers. An **Amazon Machine Image (AMI)** defines the starting OS, software, permissions, and block-device mapping. An **instance type** defines the available vCPU, memory, network, storage characteristics, architecture, and accelerators.

Instance families are optimized for different workloads:

- General purpose: balanced compute and memory.
- Compute optimized: CPU-intensive processing.
- Memory optimized: large in-memory workloads.
- Storage optimized: high local storage throughput or IOPS.
- Accelerated computing: GPU, inference, or specialized accelerators.

Choose from measured workload data. A larger instance may hide a software bottleneck without fixing it.

## 3. EC2 lifecycle and configuration

Important states include pending, running, stopping, stopped, shutting-down, and terminated. Stopping normally preserves EBS volumes but instance-store data is lost. Termination removes the instance and may delete EBS volumes according to each volume's `DeleteOnTermination` setting.

**User data** bootstraps an instance, commonly through cloud-init. Keep it idempotent, observable, and free of secrets. Use EC2 Image Builder or a controlled image pipeline for patched, repeatable AMIs. Treat manual server changes as drift.

Use an IAM instance role instead of access keys. Require IMDSv2 for instance metadata. Prefer Systems Manager Session Manager over exposed SSH when it meets the operational need.

## 4. EC2 availability and scaling

An instance is not a highly available architecture. Place replaceable instances across multiple AZs behind Elastic Load Balancing and manage them with an Auto Scaling group (ASG).

- A **launch template** defines AMI, instance type, security groups, IAM profile, storage, and user data.
- The ASG maintains minimum, desired, and maximum capacity.
- Target tracking, step, scheduled, or predictive policies can adjust capacity.
- Health checks replace unhealthy instances.
- Lifecycle hooks pause launch or termination for controlled work.
- Mixed Instances policies can improve price and capacity flexibility.

Keep session state outside individual instances. Test boot time, graceful shutdown, and scaling cooldown/warm-up assumptions.

## 5. EC2 purchasing models

- **On-Demand:** flexible usage without long-term commitment.
- **Savings Plans:** discount in exchange for a 1- or 3-year hourly spend commitment.
- **Reserved Instances:** billing discount tied to eligible EC2 attributes; some types offer capacity reservation benefits.
- **Spot Instances:** use spare capacity at deep discount but can be interrupted; design for checkpointing, diversification, and graceful termination.
- **On-Demand Capacity Reservation:** reserves capacity in a specific AZ without itself providing a usage discount.
- **Dedicated Hosts/Instances:** physical isolation or licensing/compliance use cases.

Rightsize from CloudWatch and application metrics. Include EBS, snapshots, data transfer, public IPv4, load balancers, and idle capacity in cost analysis.

## 6. Serverless compute with Lambda

AWS Lambda runs code in response to events without customers managing servers. You configure code, runtime, memory, timeout, concurrency, networking, and an execution role.

Key design ideas:

- Functions are stateless; persist durable state externally.
- Execution environments may be reused, but reuse is not guaranteed.
- More memory also changes available CPU and other resources.
- Concurrency controls simultaneous executions; reserved concurrency can protect downstream systems.
- Cold starts matter for latency-sensitive paths.
- Event sources have different retry and failure behaviours.
- Functions must be idempotent because events can be delivered more than once.
- Use destinations or dead-letter patterns where supported.
- Store secrets in Secrets Manager or Parameter Store, not environment variables in plaintext or code.

Lambda is strongest for event-driven, short-lived, variable workloads. Long-running or highly specialized workloads may fit containers or EC2 better.

## 7. Containers: ECS, EKS, and Fargate

Amazon ECR stores container images. Amazon ECS is AWS-native orchestration; Amazon EKS provides managed Kubernetes control planes. AWS Fargate runs supported ECS tasks or EKS pods without customer-managed worker instances.

ECS concepts include cluster, task definition, task, service, and capacity provider. EKS concepts include cluster, node/pod compute, Kubernetes resources, and controllers. Choose EKS when Kubernetes compatibility and ecosystem are real requirements, not only familiarity.

Containers still require patched images, vulnerability scanning, resource limits, secure task/pod identities, protected secrets, health checks, logging, and controlled deployment. An image should be immutable and promoted through environments.

## 8. Storage models

- **Object storage:** data accessed through object APIs, ideal for unstructured data, backups, logs, and data lakes. Amazon S3.
- **Block storage:** raw volumes presented like disks, ideal for boot volumes, filesystems, and databases. Amazon EBS.
- **File storage:** shared hierarchical filesystem semantics. Amazon EFS and Amazon FSx families.
- **Instance store:** temporary block storage physically attached to the EC2 host, useful for caches, buffers, and replicated scratch data.

Do not choose storage only by price per GB. Include operations, retrieval, throughput, IOPS, transfer, replication, backup, and minimum-duration charges.

## 9. Amazon S3 fundamentals

Amazon S3 is Regional object storage. A general purpose bucket contains objects identified by keys. S3 provides strong read-after-write consistency for object PUT and DELETE operations.

Core controls:

- S3 Block Public Access and private-by-default permissions.
- IAM and bucket/access-point policies.
- Object Ownership with ACLs disabled for simplified ownership.
- Encryption with S3-managed or KMS keys according to requirements.
- Versioning to retain multiple object versions.
- Object Lock for supported WORM retention use cases.
- Lifecycle rules to transition or expire current/noncurrent versions.
- Same-Region or Cross-Region Replication; replication requires versioning on source and destination.
- Access logging, CloudTrail data events, Storage Lens, and Inventory.

Versioning protects against overwrite or delete mistakes but creates noncurrent versions that continue to cost money. A normal delete adds a delete marker; permanent version deletion is different. Lifecycle rules must address both current and noncurrent data.

## 10. S3 storage classes

- **S3 Standard:** frequent access and multi-AZ resilience.
- **S3 Intelligent-Tiering:** unknown or changing access patterns; monitoring charge applies to eligible objects.
- **S3 Standard-IA:** infrequent access, multi-AZ, retrieval and minimum-duration considerations.
- **S3 One Zone-IA:** infrequent, recreatable data in one AZ.
- **S3 Glacier Instant Retrieval:** archive with millisecond access.
- **S3 Glacier Flexible Retrieval:** archive with asynchronous restore options.
- **S3 Glacier Deep Archive:** lowest-cost long-term archive with slower restore.
- **S3 Express One Zone:** high-performance single-AZ storage using directory buckets.

Match class to access pattern, recovery time, resilience, object size, and retention. Early deletion and retrieval charges can reverse expected savings.

## 11. Amazon EBS

EBS provides persistent block volumes. A volume and its attached EC2 instance normally must be in the same AZ. Common types:

- `gp3`: general-purpose SSD with independently configurable performance.
- `io2`: provisioned-IOPS SSD for demanding, latency-sensitive workloads.
- `st1`: throughput-optimized HDD for large sequential workloads.
- `sc1`: cold HDD for infrequently accessed sequential workloads.

EBS performance depends on volume type/configuration, instance EBS bandwidth, I/O size, queue depth, filesystem, and application. Monitor latency, queue length, IOPS, throughput, and burst balance where applicable.

EBS snapshots are incremental backups stored by the service. Snapshots are Regional and can create volumes in another AZ. Use application-consistent procedures for databases. Encryption propagates through supported snapshot and volume workflows. A snapshot is not proof of recovery until restoration is tested.

## 12. Amazon EFS and FSx

Amazon EFS is managed elastic NFS storage for Linux workloads. Regional EFS stores data across multiple AZs and uses mount targets for network access. EFS One Zone trades multi-AZ resilience for lower cost. Performance mode and throughput mode must match workload behaviour; AWS recommends General Purpose performance mode for normal use.

Use EFS access points for application-specific paths and identities. Apply security groups, encryption, IAM authorization where used, and lifecycle management for infrequent-access tiers.

Amazon FSx offers managed filesystems for specific ecosystems, including Windows File Server, Lustre, NetApp ONTAP, and OpenZFS. Choose based on protocol, compatibility, performance, data-management features, and operating model.

## 13. Backup, archive, and disaster recovery

Backup is a separate recoverable copy; replication is not automatically a backup because corruption or deletion may replicate.

- Define RPO and RTO.
- Use AWS Backup where supported for centralized plans and policy.
- Protect backup vault access and consider Vault Lock requirements.
- Use cross-account or cross-Region copies when risk requires them.
- Retain independent logs and encryption-key recovery plans.
- Test restores, application consistency, dependencies, and credentials.

The restore runbook should identify order: network, identity, keys/secrets, data, compute, DNS, and validation.

## 14. Relational databases with RDS

Amazon RDS manages supported relational database engines, including provisioning, backups, monitoring, and maintenance workflows. Customers still manage schema, queries, indexes, database users, network access, capacity, parameter choices, and application connection behaviour.

Use DB subnet groups spanning multiple AZs, private subnets, restricted security groups, encryption, TLS, automated backups, and deletion protection where appropriate. Secrets Manager can manage database credentials.

RDS storage, compute, engine, and deployment options vary. Monitor CPU, memory pressure, connections, storage, IOPS/latency, locks, replica lag, and slow queries. RDS Performance Insights/Database Insights and engine tools help find query bottlenecks.

## 15. Multi-AZ versus read replicas

These solve different problems:

- **Multi-AZ DB instance:** synchronous standby in another AZ for high availability and automatic failover. The standby does not serve read traffic.
- **Multi-AZ DB cluster:** writer plus readable instances across AZs for supported engines and architecture.
- **Read replica:** asynchronous copy primarily for read scaling and selected DR/migration patterns. Replication lag exists, and promotion changes it into an independent database.

Multi-AZ does not replace backups. Read replicas do not automatically guarantee zero data loss. Applications need sensible DNS handling, connection retries, timeouts, and transaction retry behaviour during failover.

## 16. Amazon Aurora

Aurora is a managed relational database compatible with MySQL or PostgreSQL. Compute instances are separated from a distributed cluster storage layer. A cluster normally has a writer endpoint, reader endpoint, and instance endpoints.

Aurora Replicas can serve reads and participate in failover. Aurora Serverless options adjust capacity for suitable variable workloads. Global Database supports cross-Region designs. Features, limits, recovery behaviour, and cost differ by Aurora engine and version, so validate the exact configuration.

## 17. DynamoDB fundamentals

Amazon DynamoDB is a managed serverless NoSQL key-value and document database. A table stores items; each item is identified by a primary key.

- A simple primary key uses a partition key.
- A composite primary key uses partition key plus sort key.
- Partition-key design distributes data and traffic.
- Query uses key conditions; Scan reads broadly and is usually less efficient.
- Global secondary indexes provide alternate partition/sort keys.
- Local secondary indexes share the table partition key and are created with the table.

Model access patterns before creating the table. Avoid hot partitions and unbounded items. DynamoDB is not a drop-in relational database.

## 18. DynamoDB capacity, consistency, and resilience

Use **on-demand capacity** for variable or unpredictable traffic and **provisioned capacity** when controlled throughput fits the workload. Adaptive capacity helps uneven access but does not eliminate poor key design.

Eventually consistent reads are the default for many read operations and may be stale briefly. Strongly consistent reads are available for supported operations on tables and local secondary indexes in one Region, with capacity/availability trade-offs. Global secondary index reads are eventually consistent.

DynamoDB supports transactions, conditional writes, TTL, Streams, point-in-time recovery, backups, encryption, and Global Tables for multi-Region replication. Applications should use conditional expressions and idempotency where concurrent updates matter.

## 19. Caching and specialized databases

Amazon ElastiCache provides managed Valkey/Redis OSS or Memcached caching. Amazon MemoryDB provides a durable Redis-compatible database. Cache-aside applications must handle cache misses, expiry, invalidation, hot keys, and database fallback. A cache improves speed but creates consistency decisions.

Other purpose-built services include:

- Amazon Redshift for analytics/data warehousing.
- Amazon OpenSearch Service for search and log analytics.
- Amazon DocumentDB for MongoDB-compatible document workloads.
- Amazon Neptune for graph use cases.
- Amazon Timestream for time-series workloads.

Compatibility labels do not guarantee identical behaviour. Validate drivers, features, transactions, operational semantics, and migration needs.

## 20. Secure application-to-data flow

Use a role per workload. Keep application and database tiers private. Restrict database SG ingress to the application SG, not broad CIDRs. Store credentials in Secrets Manager and encrypt data with appropriate KMS keys. Use VPC endpoints for private service access where useful.

Never log tokens, database passwords, customer data, or decrypted secrets. Apply data classification, least privilege, TLS, backup access separation, and CloudTrail monitoring. Protect destructive APIs with narrowly scoped roles and change controls.

## 21. Observability and troubleshooting

Use CloudWatch metrics, logs, alarms, and service-specific telemetry. Correlate symptoms across layers:

1. Confirm Region, resource ID, deployment status, quotas, and recent changes.
2. Compute: health checks, CPU/memory, disk/network, process/listener, role, boot logs, and scaling activity.
3. Storage: permissions, endpoint/DNS, mount/attachment, filesystem, capacity, IOPS, throughput, latency, and KMS access.
4. Database: endpoint, SG/DNS, credentials, TLS, connections, locks, slow queries, storage, lag, failover status, and parameter changes.
5. Application: timeouts, connection pools, retry storms, idempotency, cache behaviour, and downstream limits.
6. Validate recovery with a controlled test; avoid broad permissions or instance resizing as blind fixes.

## 22. Safe read-only lab

```bash
aws sts get-caller-identity
aws configure list
aws ec2 describe-instances --query 'Reservations[].Instances[].{ID:InstanceId,Type:InstanceType,State:State.Name,AZ:Placement.AvailabilityZone}' --output table
aws ec2 describe-volumes --query 'Volumes[].{ID:VolumeId,Type:VolumeType,Size:Size,AZ:AvailabilityZone,State:State}' --output table
aws s3api list-buckets --query 'Buckets[].Name' --output table
aws efs describe-file-systems --query 'FileSystems[].{ID:FileSystemId,State:LifeCycleState,Size:SizeInBytes.Value}' --output table
aws rds describe-db-instances --query 'DBInstances[].{ID:DBInstanceIdentifier,Engine:Engine,AZ:AvailabilityZone,MultiAZ:MultiAZ,Status:DBInstanceStatus}' --output table
aws dynamodb list-tables
aws lambda list-functions --query 'Functions[].{Name:FunctionName,Runtime:Runtime,Memory:MemorySize}' --output table
```

Inventory may be denied by learner policies. Stop if the identity or Region is unexpected. Do not create or delete resources without understanding cost and data impact.

## 23. Interview quick review

Be ready to compare EC2, Lambda, ECS/EKS, and Fargate; On-Demand, Savings Plans, Spot, and Capacity Reservations; S3, EBS, EFS, FSx, and instance store; S3 versioning, replication, lifecycle, and Object Lock; RDS Multi-AZ and read replicas; RDS and Aurora; relational databases and DynamoDB; Query and Scan; backups and replication.

Strong answers state the access pattern, failure model, consistency need, scaling mechanism, security boundary, observability, recovery method, and cost trade-off.

## Official references

- [Amazon EC2 concepts](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)
- [Amazon EBS volumes](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volumes.html)
- [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [Amazon EFS](https://docs.aws.amazon.com/efs/latest/ug/whatisefs.html)
- [RDS Multi-AZ deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html)
- [Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/CHAP_AuroraOverview.html)
- [Amazon DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html)
