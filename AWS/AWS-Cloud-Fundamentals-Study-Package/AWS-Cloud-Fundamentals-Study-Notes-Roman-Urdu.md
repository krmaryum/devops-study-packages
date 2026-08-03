# AWS Cloud Fundamentals — Roman Urdu Study Notes

## 1. Cloud computing kya hai?

Cloud computing ka matlab technology resources ko internet ya private network ke zariye zaroorat ke waqt hasil karna hai. Company ko har cheez ke liye pehle physical server khareedne ki zaroorat nahi hoti. Compute, storage, database aur dusri services on-demand mil sakti hain.

- **On-demand:** resource jab chahiye tab provision karein.
- **Elasticity:** demand barhe to capacity barhayein, kam ho to reduce karein.
- **Scalability:** system ko future growth handle karne ke qabil banayein.
- **Managed service:** AWS underlying platform ka zyada hissa operate karta hai.
- **Pay for usage:** bill service, duration, storage, requests aur data transfer par depend karta hai.

Cloud use karne se application automatically secure, highly available ya cheap nahi hoti. Sahi architecture, permissions, monitoring aur budget controls phir bhi zaroori hain.

## 2. Service models

**IaaS** mein customer zyada stack manage karta hai. EC2 mein guest operating system, patches aur application customer ki zimmedari hain. **PaaS/managed platform** mein provider zyada infrastructure sambhalta hai, jaise RDS. **SaaS** ready application hoti hai. **Serverless** mein aap code ya configuration par focus karte hain aur AWS runtime provision aur scale karta hai, jaise Lambda. Serverless ka matlab servers khatam hona nahi; servers customer se abstract ho jate hain.

[More information Click here.](./md/AWS-Service-Models-Study-Notes-Roman-Urdu.md)

## 3. Region, AZ aur edge

**Region** ek alag geographic area hai. Har Region mein multiple isolated **Availability Zones (AZs)** hoti hain. Ek AZ ek ya zyada data centres par mushtamil ho sakti hai. **Edge locations** content ko users ke qareeb deliver karti hain.

Region select karte waqt compliance, data residency, user latency, required service ki availability aur price dekhein. VPC Regional hota hai lekin subnet sirf ek AZ mein hota hai. Application ko kam az kam do AZs mein deploy karna AZ failure se protection deta hai. Multi-Region design aur zyada resilience de sakta hai, magar cost aur complexity bhi barhata hai.

[More information Click here.](./md/AWS-Regions-Availability-Zones-and-Edge-Locations-Study-Notes-Roman-Urdu.md)

## 4. Shared Responsibility Model

AWS **security of the cloud** ka zimmedar hai: data centres, physical hardware, base networking aur AWS service infrastructure. Customer **security in the cloud** ka zimmedar hai: data, users, permissions, encryption choices, workload aur configuration.

EC2 par guest OS ko patch aur harden customer karta hai. RDS mein AWS host aur database platform ka zyada hissa manage karta hai, lekin database users, network access, data aur selected settings customer manage karta hai. Managed service bhi secure configuration ki zaroorat khatam nahi karti.

## 5. AWS account aur root user

AWS account security aur billing boundary hai. Root user par MFA enable karein, root access keys kabhi create na karein aur root sirf un special tasks ke liye use karein jin mein woh lazmi ho. Daily human access ke liye IAM Identity Center/federation aur temporary credentials behtar hain.

AWS Organizations multiple accounts ko group, consolidated billing aur **SCP guardrails** provide karta hai. SCP permission grant nahi karta; woh maximum allowed access limit karta hai. Production, development, security aur shared services ko separate accounts mein rakhna blast radius kam karta hai.

Resources par `Owner`, `Environment`, `Application` aur `CostCenter` jaise consistent tags lagayein.

## 6. IAM

IAM authentication aur authorisation control karta hai.

- **Principal:** identity jo AWS request kar sakti hai.
- **IAM user:** account ke andar long-term identity; is ka use minimum rakhein.
- **IAM role:** assume hone wali identity jo temporary credentials deti hai.
- **Policy:** JSON rules jin mein Effect, Action, Resource aur optional Condition hota hai.
- **Identity policy:** user, group ya role ke sath attach hoti hai.
- **Resource policy:** S3 bucket jaise resource ke sath attach hoti hai.

Pehle koi access na dein, phir sirf required permissions grant karein—isko **least privilege** kehte hain. Explicit `Deny`, `Allow` par priority rakhta hai. EC2, Lambda, CI/CD aur cross-account access ke liye roles use karein. Long-term keys ko code, Git repository, AMI ya user data mein na rakhein. MFA enable karein aur unused permissions review karein.

## 7. VPC networking

VPC ek isolated virtual network hai jo poore Region mein span karta hai. CIDR ranges ko pehle plan karein taake future connected networks overlap na karein.

- **Subnet:** ek AZ ke andar IP range.
- **Route table:** traffic ka next destination decide karti hai; most-specific route win karta hai.
- **Internet Gateway:** VPC ko internet connectivity deta hai.
- **Public subnet:** aam tor par route table mein IGW ka route hota hai. Instance ko public IP/IPv6 aur allowed security rules bhi chahiye.
- **Private subnet:** direct inbound internet route nahi hota.
- **NAT Gateway:** private IPv4 workloads ko outbound internet access deta hai. Better resilience ke liye per-AZ NAT use hota hai, magar cost ko monitor karein.
- **VPC endpoint:** supported AWS service tak private access deta hai.
- **Security Group:** stateful, allow-only firewall jo network interface ke sath hota hai.
- **NACL:** subnet-level stateless rules; allow aur deny dono ho sakte hain.

Connection ke liye DNS, routes, security rules aur application listener sab sahi hone chahiye.

## 8. EC2 compute

EC2 instance virtual server hai. **AMI** starting OS/software image hoti hai aur **instance type** CPU, memory aur networking capacity define karta hai. User data se bootstrap kiya ja sakta hai, lekin secrets user data mein nahi rakhne chahiye.

EBS persistent block storage hai jabke instance store host lifecycle se linked temporary storage hai. AWS APIs ke liye instance role use karein aur metadata ke liye IMDSv2. Replaceable EC2 instances ko load balancer ke peeche Auto Scaling group mein multiple AZs mein rakhein.

## 9. Storage: S3, EBS, EFS

**S3** Regional object storage hai. Objects buckets ke andar keys ke zariye identify hote hain. Block Public Access, bucket policies, encryption, versioning, lifecycle, replication aur Object Lock important controls hain.

**EBS** EC2 ke sath use hone wala block storage hai. Volume ek AZ mein banta hai; snapshots Regional hote hain aur doosri AZ mein naya volume bana sakte hain.

**EFS** managed shared NFS filesystem hai jis ko multiple Linux instances ek sath mount kar sakti hain. Objects ke liye S3, disk/block semantics ke liye EBS aur shared filesystem ke liye EFS choose karein.

## 10. Databases

**RDS** managed relational database service hai. **Multi-AZ** availability aur failover improve karta hai; yeh primary read-scaling solution nahi. **Read replica** read traffic scale karti hai. Aurora MySQL/PostgreSQL-compatible cloud-optimised relational database hai.

**DynamoDB** managed serverless NoSQL key-value/document database hai. Is mein access patterns aur partition key design bohat important hai. **ElastiCache** Redis/Valkey ya Memcached cache se latency aur database load kam karta hai.

## 11. Load balancing aur autoscaling

ALB HTTP/HTTPS traffic ko host aur path jaise Layer 7 rules se route karta hai. NLB high-performance TCP/UDP/TLS Layer 4 traffic ke liye hota hai. Health checks unhealthy target ko traffic dena rok dete hain.

Auto Scaling group minimum, desired aur maximum capacity manage karta hai. Scaling metrics ya schedule par ho sakti hai. Real availability ke liye healthy targets ko multiple AZs mein distribute karna aur application state ko handle karna zaroori hai.

## 12. DNS aur content delivery

Route 53 DNS, domains aur health-based routing deta hai. CloudFront edge par content cache karke latency aur origin load kam karta hai. ACM TLS certificates manage karta hai. WAF web requests filter karta hai aur Shield DDoS protection capabilities deta hai.

## 13. Serverless aur messaging

- **Lambda:** event-driven code run karta hai; concurrency, retry aur idempotency samjhein.
- **API Gateway:** APIs publish aur protect karta hai.
- **SQS:** queue ke zariye producer aur consumer ko decouple karta hai.
- **SNS:** push-based publish/subscribe fan-out.
- **EventBridge:** events ko services aur applications tak route karta hai.
- **Step Functions:** multi-step workflow, state aur retries coordinate karta hai.

Queue traffic spike absorb kar sakti hai, lekin consumer ko duplicate messages aur failures safely handle karne chahiye. Dead-letter queue configure karna useful hai.

## 14. Containers

ECR container images store karta hai. ECS AWS-native container orchestration hai. EKS managed Kubernetes control plane provide karta hai. Fargate supported ECS/EKS workloads ke liye serverless compute deta hai. Container image patching, vulnerability scanning, least privilege aur secret protection phir bhi aap ki zimmedari hain.

## 15. Monitoring, audit aur security

- **CloudWatch:** metrics, logs, dashboards aur alarms.
- **CloudTrail:** AWS account/API activity ka audit record.
- **AWS Config:** resource configuration history aur compliance rules.
- **Systems Manager:** inventory, patching, automation, Session Manager aur Parameter Store.
- **GuardDuty:** managed threat detection.
- **Security Hub:** security findings aggregate karta hai.
- **Inspector:** supported workloads ki vulnerabilities identify karta hai.
- **Macie:** S3 mein sensitive data discover karta hai.

KMS encryption keys control karta hai. Secrets Manager secrets ko store aur rotate kar sakta hai. Data in transit par TLS aur recovery ke liye tested backups use karein. Logs ko sirf collect nahi, protect, retain, query aur alarms ke sath connect bhi karein.

## 16. Well-Architected ke six pillars

1. Operational Excellence
2. Security
3. Reliability
4. Performance Efficiency
5. Cost Optimization
6. Sustainability

Architecture review continuous process hai. Har decision mein trade-offs, risks aur business requirements document karein.

## 17. High availability aur disaster recovery

High availability downtime kam karti hai. Fault tolerance failure ke bawajood service ko minimum interruption ke sath chalane ki koshish karti hai. Single points of failure remove karein, multiple AZs use karein, automatic replacement aur restore tests karein.

**RTO** target restore time hai. **RPO** time mein measured acceptable data loss hai. Multi-Region strategies mein backup/restore, pilot light, warm standby aur active-active shamil hain. Zyada readiness ka aam tor par zyada cost hota hai.

## 18. Cost management

On-Demand flexible pricing deta hai. Savings Plans ya reservations commitment ke badle eligible usage ko cheaper bana sakti hain. Spot sasta ho sakta hai lekin interrupt ho sakta hai, is liye sirf fault-tolerant workload use kare.

AWS Budgets alerts set karein, Cost Explorer dekhein, tags use karein, instances rightsize karein, non-production resources schedule karein, S3 lifecycle rules lagayein aur unused volumes, IPs, snapshots aur load balancers remove karein. NAT gateway, data transfer aur excessive logs ke charges bhi check karein. Free Tier ko zero-bill guarantee na samjhein.

## 19. Infrastructure as Code

CloudFormation aur Terraform infrastructure ko version-controlled code mein define karte hain. Plan review, CI/CD validation, limited deployment role, environment separation aur drift detection use karein. Manual production changes kam se kam hon aur har change auditable ho.

## 20. Safe practice commands

Learner account ya sandbox use karein. Pehle temporary identity configure, explicit Region select aur budget alert create karein.

```bash
aws sts get-caller-identity
aws configure list
aws ec2 describe-regions --query 'Regions[].RegionName' --output table
aws ec2 describe-vpcs --query 'Vpcs[].{Vpc:VpcId,CIDR:CidrBlock}' --output table
aws s3api list-buckets --query 'Buckets[].Name' --output table
aws cloudwatch list-metrics --max-items 5
```

Har change se pehle account, identity aur Region confirm karein. Root credentials aur access keys Git mein kabhi commit na karein.

## 21. Troubleshooting sequence

1. Caller identity, account, Region aur resource ID verify karein.
2. Exact error parhein; IAM policy, resource policy, SCP aur KMS permissions check karein.
3. Network ke liye DNS, route, IGW/NAT/endpoint, SG, NACL aur return path check karein.
4. Target health, listening port, OS firewall, application config aur dependencies dekhein.
5. CloudWatch logs/metrics, CloudTrail events aur recent changes inspect karein.
6. Root cause ko code mein fix, outcome verify aur incident document karein.

## Official references

- [AWS Global Infrastructure](https://aws.amazon.com/about-aws/global-infrastructure/)
- [AWS Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)
- [IAM security best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [VPC and subnet basics](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-subnet-basics.html)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [AWS Cost Management](https://docs.aws.amazon.com/cost-management/latest/userguide/what-is-costmanagement.html)
