# AWS Compute, Storage and Databases — Roman Urdu Study Notes

## 1. Service selection ka sahi tareeqa

Service ko naam ya popularity se nahi, workload requirement se choose karein. Compute ke liye OS control, runtime, scaling, startup, state, GPU aur operations dekhein. Storage ke liye object/block/file semantics, latency, sharing, durability aur recovery dekhein. Database ke liye relationships, transactions, query pattern, consistency, throughput aur availability samjhein.

Managed service AWS ka operational hissa kam karta hai, lekin customer data, identity, network access, schema, monitoring, backup choices aur cost ka zimmedar rehta hai.

## 2. Amazon EC2

EC2 virtual server hai. **AMI** starting OS, software aur block-device mapping define karti hai. **Instance type** vCPU, memory, network, storage characteristics, architecture aur accelerators define karta hai.

- General purpose: balanced compute/memory.
- Compute optimized: CPU-intensive workload.
- Memory optimized: large in-memory workload.
- Storage optimized: high local IOPS/throughput.
- Accelerated computing: GPU/inference.

Instance size measured metrics se choose karein. Bara instance poor code ya slow query ka root cause fix nahi karta.

## 3. EC2 lifecycle aur secure configuration

Common states pending, running, stopping, stopped aur terminated hain. Stop par EBS aam tor par rehta hai, lekin instance-store data loss hota hai. Termination par EBS ka result `DeleteOnTermination` setting par depend karta hai.

User data bootstrap ke liye hai. Us ko idempotent aur observable rakhein; secret na rakhein. Controlled image pipeline se patched AMIs banayein. AWS API access ke liye instance role aur metadata ke liye IMDSv2 use karein. Suitable cases mein public SSH ki jagah Systems Manager Session Manager behtar hai.

## 4. Availability aur Auto Scaling

Single EC2 instance highly available architecture nahi. Replaceable instances ko multiple AZs mein load balancer ke peeche Auto Scaling group mein rakhein.

- Launch template AMI, type, SG, role, storage aur user data define karta hai.
- ASG minimum, desired aur maximum capacity maintain karta hai.
- Scaling metric, step, schedule ya prediction par ho sakti hai.
- Health checks unhealthy instance replace karte hain.
- Lifecycle hook launch/termination ko controlled work ke liye pause karta hai.

Session aur durable state instance ke bahar rakhein.

## 5. EC2 purchasing models

- **On-Demand:** commitment ke baghair flexible usage.
- **Savings Plans:** 1 ya 3 saal ke hourly spend commitment par discount.
- **Reserved Instances:** eligible EC2 configuration par billing discount.
- **Spot:** spare capacity sasti, magar interrupt ho sakti hai; fault-tolerant workload ke liye.
- **Capacity Reservation:** specific AZ mein capacity reserve; khud discount nahi.
- **Dedicated Host/Instance:** isolation ya licensing/compliance.

Cost mein EBS, snapshots, transfer, public IPv4, load balancer aur idle capacity bhi include karein.

## 6. AWS Lambda

Lambda event ke response mein code run karta hai aur customer servers manage nahi karta. Code, runtime, memory, timeout, concurrency, networking aur execution role configure kiye jate hain.

- Function ko stateless samjhein; durable state bahar store karein.
- Execution environment reuse ho sakta hai, guarantee nahi.
- Memory badhne se CPU resources bhi change ho sakte hain.
- Reserved concurrency downstream database ko protect kar sakti hai.
- Cold start latency-sensitive request par matter karta hai.
- Retry behaviour event source ke mutabiq different hota hai.
- Duplicate event ke liye function idempotent banayein.

Lambda short, event-driven aur variable workload ke liye strong hai. Long-running/specialized workload containers ya EC2 par behtar ho sakta hai.

## 7. ECS, EKS aur Fargate

ECR container images store karta hai. ECS AWS-native container orchestration hai. EKS managed Kubernetes control plane deta hai. Fargate supported ECS tasks/EKS pods ko customer-managed worker servers ke baghair run karta hai.

ECS mein cluster, task definition, task, service aur capacity provider important hain. EKS tab choose karein jab Kubernetes ecosystem/compatibility real requirement ho.

Containers mein image patching, scanning, resource limits, workload role, secrets, health checks, logs aur deployment safety phir bhi zaroori hain.

## 8. Storage models

- **Object:** API se objects; S3.
- **Block:** disk jaisa raw volume; EBS.
- **File:** shared hierarchical filesystem; EFS/FSx.
- **Instance store:** EC2 host ke sath temporary storage; cache/scratch data.

Sirf per-GB price na dekhein. Operations, retrieval, IOPS, throughput, transfer, minimum duration aur backup cost bhi hoti hai.

## 9. Amazon S3

S3 Regional object storage hai. General purpose bucket mein objects keys se identify hote hain. Object PUT aur DELETE ke liye strong read-after-write consistency milti hai.

Important controls:

- Block Public Access.
- IAM, bucket aur access-point policies.
- Object Ownership aur disabled ACLs.
- S3-managed ya KMS encryption.
- Versioning.
- Object Lock/WORM retention.
- Lifecycle transitions aur expiry.
- Same/Cross-Region Replication; source aur destination versioning required.
- CloudTrail data events, Storage Lens aur Inventory.

Versioning accidental overwrite/delete se protection deta hai, lekin old versions cost karte rehte hain. Lifecycle mein current aur noncurrent versions dono handle karein.

## 10. S3 storage classes

- Standard: frequent, multi-AZ.
- Intelligent-Tiering: changing/unknown pattern.
- Standard-IA: infrequent, multi-AZ, retrieval charges.
- One Zone-IA: recreatable single-AZ data.
- Glacier Instant: archive with millisecond access.
- Glacier Flexible: asynchronous archive restore.
- Glacier Deep Archive: long-term lowest-cost archive.
- Express One Zone: high-performance single-AZ directory bucket storage.

Retrieval time, minimum duration aur early deletion charges check karein.

## 11. Amazon EBS

EBS persistent block storage hai. Volume aur attached instance aam tor par same AZ mein hone chahiye.

- `gp3`: general-purpose SSD.
- `io2`: demanding provisioned-IOPS workload.
- `st1`: large sequential throughput HDD.
- `sc1`: cold sequential HDD.

Performance volume settings ke sath instance bandwidth, I/O size, queue depth, filesystem aur app par depend karti hai. Latency, queue, IOPS aur throughput monitor karein.

EBS snapshots incremental backups hain. Snapshot Regional hota hai aur doosri AZ mein volume bana sakta hai. Database ke liye application-consistent snapshot procedure use karein. Restore test ke baghair snapshot recovery ka proof nahi.

## 12. EFS aur FSx

EFS managed elastic NFS filesystem hai. Regional EFS multiple AZs mein data store karta hai; mount targets network access dete hain. EFS One Zone lower cost ke badle single-AZ risk leta hai. General Purpose performance mode normal workloads ke liye recommended hai; throughput mode workload ke mutabiq choose karein.

EFS access points application-specific path aur identity provide karte hain. SG, encryption, IAM authorization aur lifecycle use karein.

FSx Windows File Server, Lustre, NetApp ONTAP aur OpenZFS jaise managed filesystems deta hai. Protocol aur workload compatibility se choose karein.

## 13. Backup aur disaster recovery

Replication automatically backup nahi, kyunke deletion/corruption replicate ho sakti hai.

- RPO aur RTO define karein.
- AWS Backup se supported resources ki plans centralize karein.
- Backup vault access protect karein.
- Risk ke mutabiq cross-account/cross-Region copy rakhein.
- Encryption keys aur secrets ki recovery plan banayein.
- Restore aur application consistency regularly test karein.

## 14. Amazon RDS

RDS supported relational engines ka managed provisioning, backup, monitoring aur maintenance workflow deta hai. Customer schema, queries, indexes, DB users, network access, capacity aur connection behaviour manage karta hai.

DB subnet group multiple AZs mein banayein, private subnets/SG use karein, TLS/encryption, automated backups aur deletion protection enable karein. Credentials Secrets Manager mein rakhein.

CPU, memory, connections, storage, IOPS/latency, locks, slow queries aur replica lag monitor karein.

## 15. Multi-AZ versus read replica

- **Multi-AZ DB instance:** doosri AZ mein synchronous standby, HA/failover ke liye. Standby read traffic serve nahi karta.
- **Multi-AZ DB cluster:** writer aur readable instances supported architecture ke mutabiq multiple AZs mein.
- **Read replica:** asynchronous copy, mainly read scaling aur selected DR/migration. Replication lag hota hai.

Multi-AZ backup replace nahi karta. Read replica zero data loss guarantee nahi. App ko DNS, timeout, retry aur connection pool failover handle karna chahiye.

## 16. Amazon Aurora

Aurora MySQL/PostgreSQL-compatible managed relational database hai. Compute instances distributed cluster storage se separate hoti hain. Cluster writer endpoint, reader endpoint aur instance endpoints deta hai.

Aurora Replicas reads aur failover mein help karte hain. Serverless suitable variable workloads ki capacity adjust kar sakta hai. Global Database cross-Region designs support karta hai. Exact engine/version ki features aur limits verify karein.

## 17. DynamoDB data model

DynamoDB managed serverless NoSQL key-value/document database hai. Table items store karti hai.

- Simple key: partition key.
- Composite key: partition key + sort key.
- Partition key data aur traffic distribute karti hai.
- Query key conditions use karta hai.
- Scan broad table read karta hai aur aam tor par less efficient hai.
- GSI alternate partition/sort keys deta hai.
- LSI same partition key use karta hai aur table ke sath create hota hai.

Table banane se pehle access patterns design karein. Hot partition aur unbounded items se bachain.

## 18. DynamoDB capacity aur consistency

On-demand variable traffic ke liye aur provisioned controlled predictable throughput ke liye use hota hai. Adaptive capacity poor key design ko complete fix nahi karta.

Eventually consistent read temporarily stale ho sakta hai. Supported table/LSI operations par strongly consistent read available hai, lekin GSI reads eventually consistent hoti hain.

DynamoDB transactions, conditional writes, TTL, Streams, PITR, backups, encryption aur Global Tables support karta hai. Concurrent updates ke liye conditions aur idempotency use karein.

## 19. Cache aur specialized databases

ElastiCache managed Valkey/Redis OSS ya Memcached caching deta hai. MemoryDB durable Redis-compatible database hai. Cache-aside design ko miss, expiry, invalidation, hot keys aur DB fallback handle karna hota hai.

Redshift analytics warehouse, OpenSearch search/log analytics, DocumentDB document workloads, Neptune graph aur Timestream time-series ke liye hain. Compatibility label ko exact equivalence na samjhein; features aur drivers test karein.

## 20. Secure application-to-data flow

Har workload ka separate IAM role ho. App aur DB private subnets mein rakhein. DB SG sirf app SG se required port allow kare. Secrets Manager credentials aur KMS encryption use karein. Suitable service access ke liye VPC endpoint use karein.

Passwords, tokens aur customer data logs mein na likhein. Destructive APIs ko narrow role aur change control se protect karein.

## 21. Troubleshooting

1. Region, resource ID, status, quota aur recent changes check karein.
2. Compute: health, CPU/memory, disk/network, process/listener, role, boot logs, scaling activity.
3. Storage: IAM, DNS/endpoint, mount/attach, filesystem, capacity, IOPS, throughput, latency, KMS.
4. Database: endpoint, SG, credentials, TLS, connections, locks, slow queries, lag, failover, parameters.
5. App: timeouts, pool, retry storm, idempotency, cache aur downstream limits.
6. Controlled test se fix verify karein; blind resizing ya admin permissions na dein.

## 22. Safe read-only lab

```bash
aws sts get-caller-identity
aws configure list
aws ec2 describe-instances --query 'Reservations[].Instances[].{ID:InstanceId,Type:InstanceType,State:State.Name,AZ:Placement.AvailabilityZone}' --output table
aws ec2 describe-volumes --query 'Volumes[].{ID:VolumeId,Type:VolumeType,Size:Size,AZ:AvailabilityZone,State:State}' --output table
aws s3api list-buckets --query 'Buckets[].Name' --output table
aws efs describe-file-systems
aws rds describe-db-instances --query 'DBInstances[].{ID:DBInstanceIdentifier,Engine:Engine,MultiAZ:MultiAZ,Status:DBInstanceStatus}' --output table
aws dynamodb list-tables
aws lambda list-functions --query 'Functions[].{Name:FunctionName,Runtime:Runtime,Memory:MemorySize}' --output table
```

Identity/Region unexpected ho to stop karein. Cost aur data impact samjhe baghair create/delete na karein.

## Official references

- [Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)
- [Amazon EBS](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volumes.html)
- [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [Amazon EFS](https://docs.aws.amazon.com/efs/latest/ug/whatisefs.html)
- [RDS Multi-AZ](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html)
- [Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/CHAP_AuroraOverview.html)
- [Amazon DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html)
