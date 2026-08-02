# AWS Architecture aur High Availability Study Notes — Roman Urdu

## 1. Architecture, availability aur reliability

Architecture components, responsibilities, data flow aur operational controls ka design hai jo business requirements poora karta hai.

**Availability** woh percentage hai jab workload intended form mein usable ho. **Reliability** zyada broad hai: workload poori lifecycle mein sahi kaam kare, demand/change handle kare, failure detect kare, heal ho aur recover kare.

High availability zero downtime ka wada nahin. Is ka matlab unacceptable single points of failure remove karna aur redundancy, isolation, automation aur tested recovery se defined target meet karna hai.

Server ka `running` hona user service ka proof nahin; login, checkout, DNS ya dependency fail ho sakti hai.

## 2. AWS Well-Architected Framework

Six pillars:

1. Operational Excellence
2. Security
3. Reliability
4. Performance Efficiency
5. Cost Optimization
6. Sustainability

Reliability ke four areas:

- **Foundations:** quotas, accounts, network aur capacity ready hon.
- **Workload architecture:** components aur interactions failure prevent/contain karein.
- **Change management:** demand aur deployments monitor, automate, test aur rollback hon.
- **Failure management:** failure detect, isolate, heal, backup aur recover ho.

Zyada availability normally zyada cost aur complexity laati hai. Business impact ke mutabiq design choose karein.

## 3. Services se pehle requirements

- critical user journey aur business impact
- availability SLO
- peak aur failure-mode capacity
- data integrity, residency aur consistency
- latency aur geography
- dependency inventory aur owner
- RTO aur RPO
- compliance/audit
- budget aur operational maturity

In requirements ke baghair architecture diagram sirf icons ka drawing hai.

## 4. Region aur Availability Zone

AWS **Region** separate geographic area aur doosri Regions se isolation boundary hai. Regional resources automatically doosri Region mein copy nahin hotay.

**Availability Zone (AZ)** Region ke andar isolated location hai jisme independent facilities hoti hain. AZs low-latency, high-bandwidth redundant network se connected hoti hain.

- Global examples: IAM, Route 53
- Regional examples: VPC, ALB, Auto Scaling group, Lambda, DynamoDB
- Zonal examples: subnet, EC2 instance, EBS, NAT gateway

Har service ka exact scope verify karein. Multi-account physical AZ alignment ke liye AZ ID use karein; historical accounts mein `us-east-1a` jaisa letter doosray account ke same physical AZ ko show na kare.

## 5. Multi-AZ three-tier architecture

```text
Users
  -> Route 53
  -> CloudFront + WAF
  -> public subnets mein multi-AZ ALB
  -> private subnets mein multi-AZ stateless application
  -> Multi-AZ database / regional managed data service
```

Supporting design:

- NAT required ho to per-AZ NAT gateway
- supported AWS services ke liye VPC endpoints
- objects/static files ke liye S3
- cache ke liye multi-AZ ElastiCache replication group
- decoupling ke liye SQS/EventBridge
- CloudWatch, CloudTrail, Config, logs, traces aur alarms

Application server ko sirf outbound internet ki wajah se public subnet mein na rakhein.

## 6. Elastic Load Balancing

Load balancer traffic ko healthy registered targets tak bhejta hai.

- **ALB:** Layer 7 HTTP/HTTPS, host/path routing
- **NLB:** Layer 4 TCP/UDP/TLS, high performance aur static-IP related use cases
- **GWLB:** virtual network appliances

Listener traffic accept karta, rule routing decision karta, target group backends aur health check define karta hai.

Multiple AZs enable karein aur har AZ mein healthy capacity rakhein. Health endpoint sirf hard-coded `200` na ho; real readiness check kare. **Liveness** poochta process restart hona chahiye? **Readiness** poochta traffic milna chahiye?

## 7. Auto Scaling aur self-healing

ASG desired EC2 capacity maintain karta, unhealthy instance replace aur AZs mein capacity balance karta hai.

- versioned launch template
- min/desired/max capacity
- multiple AZ subnets
- health check aur grace period
- target tracking/step/scheduled policies
- instance refresh aur warm-up
- termination aur scale-in protection

Load-related metric use karein: requests per target, queue depth per worker ya latency. Sirf CPU har workload ki capacity nahin batata.

Failure-mode capacity plan karein. Aik AZ loss ke baad baqi AZ ko full traffic handle karna ho ya graceful load shedding honi chahiye.

## 8. Stateless compute

Stateless node replace/scale honay par user state lose nahin karta.

- session shared durable store ya safe token mein
- files S3/EFS mein, instance disk par nahin
- hard-coded instance IP avoid
- background work queue par aur handler idempotent
- sticky session sirf zaroorat par
- startup images/containers/user data/config management se automate

Immutable deployment mein manual patching ke bajaye tested instance/task replace hota hai.

## 9. Network availability

Critical tiers ke liye kam az kam do AZs use karein. Har AZ mein public/private subnets. Resilient egress chahiye to private subnet ko same-AZ NAT gateway dein. Single NAT gateway zonal SPOF aur cross-AZ path ban sakta hai.

VPC endpoints NAT/internet dependency kam karte hain. Route tables, SGs, NACLs, DNS, IP capacity, Transit Gateway, VPN/Direct Connect aur firewall appliances sab dependency map ka hissa hain.

Hybrid connection ke devices, tunnels, locations aur providers redundant hon. Failover path regularly test karein.

## 10. Database HA

### RDS Multi-AZ

Traditional Multi-AZ DB instance doosri AZ mein synchronous standby rakhta hai. RDS failover karke DNS endpoint update karta hai. Application ko reconnect karna aur DNS refresh karna hota hai.

Standby read scaling ke liye nahin. Read traffic ke liye read replica ya suitable Multi-AZ cluster/read endpoint use karein. Read replica aur HA standby aik cheez nahin.

### Aurora

Aurora compute ko distributed multi-AZ storage se separate karta hai. Readers multiple AZs mein, correct writer/reader endpoint, client retries aur failover test karein. Global Database cross-Region help karta hai lekin promotion, routing aur consistency plan phir bhi chahiye.

### DynamoDB

DynamoDB regional multi-AZ managed service hai. Good partition key, correct capacity mode, PITR, backups aur alarms use karein. Global tables multi-Region multi-active replication deti hain; conflict, consistency aur application routing ka design zaroori rehta hai.

### ElastiCache

Replication group, other-AZ replicas, automatic failover aur cluster-aware client use karein. Cache normally rebuildable honi chahiye.

## 11. Storage aur replication

### S3

S3 regional data ko multiple AZs mein redundant store karta hai. Versioning, encryption, lifecycle, zaroorat par Object Lock aur tested backups use karein.

CRR eligible objects ko asynchronously doosri Region copy karta hai. Replication backup nahin; bad deletion/corruption configuration ke mutabiq replicate ho sakti hai. Purane objects ke liye Batch Replication chahiye ho sakti hai.

### EBS

EBS zonal hai. Snapshot backup/recovery ke liye use hota hai. Doosri AZ ka instance original volume seedha attach nahin kar sakta.

### EFS

Regional EFS multiple AZs se access hota hai. One Zone class lower availability ke trade-off ke sath choose karein.

## 12. Route 53 aur CloudFront

Route 53 policies: simple, weighted, latency, failover, geolocation, geoproximity, IP-based aur multivalue.

- **Failover:** active/passive primary + secondary
- **Weighted:** traffic split ya gradual migration
- **Latency:** user ko low-latency Region ki taraf

DNS failover instant nahin. TTL, recursive resolver/client cache, health interval, failure threshold aur application warm-up recovery time ko affect karte hain.

Health check complete user-serving path ko represent kare. False positive broken system ko traffic dega; false negative healthy capacity remove karega.

CloudFront edge cache origin load aur latency kam karta hai. Origin group selected failure par primary se secondary origin tak `GET`, `HEAD` aur configured `OPTIONS` failover kar sakta hai; `POST`/`PUT` ke liye same assumption na karein.

## 13. Distributed-system resilience

Synchronous hard dependencies ki lambi chain failure chance aur latency barhati hai. Jahan immediate response zaroori na ho, queue/event use karein.

- timeout caller deadline se chota
- bounded retry with exponential backoff + jitter
- mutating operation idempotent
- unhealthy dependency ke liye circuit breaker
- finite queue + DLQ
- capacity/tenant/cell isolation ke liye bulkhead
- graceful degradation aur load shedding
- safe fallback cache
- static stability: failure mein immediately new resources banaye baghair operate karna

Har layer par retry na lagayein; aik retry owner aur limited budget define karein.

## 14. Backup vs HA

HA operational redundant capacity se component failure handle karti hai. Backup historical data ko deletion, corruption, ransomware aur operator error se restore karta hai. Replication current copy banati aur bad change bhi copy kar sakti hai.

Backup design:

- protected data/config inventory
- automated schedule/retention
- appropriate separate account/Region/vault control
- encryption aur restricted restore permissions
- immutability/vault lock where required
- job failure aur recovery-point age monitoring
- regular isolated restore test
- full application/data/user journey validation

## 15. RTO aur RPO

- **RTO:** outage ke baad service restore honay ka maximum acceptable waqt.
- **RPO:** last usable recovery point se incident tak maximum acceptable data-loss window.

RTO 1 hour aur RPO 15 minutes ka matlab service aik hour ke andar wapas aur takreeban 15 minutes se zyada committed data loss acceptable nahin.

Yeh business requirements hain, service ki marketing values nahin. Har critical workload/journey ke liye define karein.

## 16. Disaster-recovery strategies

### Backup and restore

Disaster ke baad infrastructure recreate aur data restore. Steady cost sab se kam, RTO longest. IaC, account bootstrap, restore aur validation automate karein.

### Pilot light

Recovery Region mein critical data aur core services ready; application capacity off/minimal. Recovery par scale aur traffic switch. Restore-only se faster, lekin replication aur configuration ready chahiye.

### Warm standby

Complete lekin reduced-capacity stack running. Failure par scale up aur route. Faster RTO, zyada cost. Stack continuously patched/tested ho.

### Multi-site active/active

Multiple Regions traffic serve karti hain. Potential shortest RTO/low RPO, magar highest cost aur complexity. Multi-Region writes, conflicts, routing, deployments aur dependencies mature design mangte hain.

Naam dekh kar strategy choose na karein; test se measured RTO/RPO prove karein.

## 17. Multi-Region questions

- writes ka authoritative system kaun?
- active/passive ya active/active?
- replication aur observed lag kya hai?
- conflict kaise prevent/resolve hoga?
- failover trigger aur authority kis ki?
- DNS/traffic movement aur caching delay?
- certs, secrets, KMS, IAM, quotas, images aur dependencies ready?
- recovery Region full traffic handle kar sakti?
- failback mein data loss kaise rokein?
- user perspective se recovery proof kya hai?

Multi-Region khud new failure modes introduce karti hai. Sirf justified requirement par use karein.

## 18. Change safety

Version control, IaC, peer review, automated tests, change sets, immutable artifacts, progressive deployment, health gates aur rollback use karein.

Rolling/multi-Region deployment mein backward compatibility rakhein. Database ke liye expand-and-contract migration. Old code rollback tab fail ho sakta hai jab schema ya side effect irreversible ho.

Pipeline, artifact store, repository, KMS keys, IAM roles, DNS aur break-glass access bhi recoverable hon.

## 19. Monitoring aur automation

- end-to-end SLO aur user journey
- traffic, errors, latency, saturation
- healthy targets aur per-AZ capacity
- ASG desired/in-service state
- DB connections, lag, failover, storage, latency
- queue depth aur oldest age
- DNS/endpoint synthetic probes
- backup success, recovery-point age, restore test
- service quotas aur capacity

Bad health signal dangerous auto-failover chala sakta hai. Composite evidence, stabilization window, safe defaults aur operator control rakhein.

## 20. Reliability testing

- controlled RDS failover
- app instance terminate aur replacement verify
- aik AZ remove karke surviving capacity test
- latency/error/timeout inject
- isolated restore aur data validation
- regional DR exercise aur actual RTO/RPO measure
- failback test
- communication roles ke sath game day

Fault Injection Service controlled experiment mein help kar sakta hai. Stop condition aur limited blast radius zaroor ho.

## 21. Common mistakes

- do instances lekin dono aik AZ mein
- multi-AZ compute magar single-AZ DB/NAT/firewall
- health check sirf static page
- AZ loss ke baad spare capacity nahin
- read replica ko Multi-AZ standby samajhna
- replica ko backup samajhna
- DNS failover instant assume karna
- DR Region mein data hai magar IAM/KMS/secrets/quota missing
- untested manual runbook
- conflict design ke baghair active/active
- har layer par retry
- backup successful magar restore kabhi test nahin

## 22. Interview differences

- Region geographic isolation; AZ Region ke andar isolated location.
- Multi-AZ local availability; multi-Region regional DR/global service.
- ALB traffic distribute; ASG healthy compute capacity maintain/scale.
- RDS Multi-AZ standby HA; read replica mainly read scaling/replication.
- RTO acceptable restore time; RPO acceptable data-loss window.
- Backup history restore; replication current copy.
- Active/passive secondary path; active/active multiple sites serve.
- HA tab prove hoti hai jab failure test hota hai.

## 23. Final mental model

```text
Business requirement
  -> availability + RTO + RPO
  -> failure domains aur dependencies
  -> isolate + duplicate critical capability
  -> real failure detect
  -> reroute / replace / restore
  -> data aur user journey verify
  -> failover + failback rehearse
  -> learn aur improve
```

Reliable architecture diagram mein AWS icons ki tadaad nahin. Asal reliability tested ability hai ke component, AZ, Region, dependency, change ya insan fail ho to service chalti rahe ya agreed waqt mein recover ho.
