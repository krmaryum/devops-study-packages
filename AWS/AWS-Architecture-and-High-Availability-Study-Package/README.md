# AWS Architecture and High Availability Study Package

Package 20 in the DevOps study series. This package explains reliable AWS architecture: the Well-Architected Framework, Regions and Availability Zones, multi-AZ application tiers, Elastic Load Balancing, Auto Scaling, stateless design, database availability, DNS and edge routing, failure isolation, recovery objectives, backups, and multi-Region disaster-recovery strategies.

## Included files

- `AWS-Architecture-and-High-Availability-Study-Notes.md` — detailed English notes
- `AWS-Architecture-and-High-Availability-Study-Notes-Roman-Urdu.md` — Roman Urdu companion notes
- `AWS-Multi-AZ-Highly-Available-Architecture-Poster.png` — resilient three-tier architecture across Availability Zones
- `AWS-Disaster-Recovery-Strategies-Poster.png` — RTO/RPO and DR strategy comparison
- `AWS-Architecture-and-High-Availability-Interview-MCQ-model-25-Questions.html` — interactive quiz with timer, shuffled questions and choices, scoring, and explanations

## Study order

1. Read the English or Roman Urdu notes.
2. Trace requests and failures through the multi-AZ poster.
3. Compare recovery strategies against business RTO/RPO on the DR poster.
4. Complete the design reviews and failure-injection exercises.
5. Take the 25-question quiz and aim for at least 80%.

## Reliability principles

- Begin with business availability, RTO, RPO, data, and compliance requirements.
- Remove single points of failure across every tier—not only compute.
- Use fault isolation, health-based routing, bounded retries, and automatic recovery.
- Backups and replicas solve different problems; test restoration and failover.
- Keep recovery infrastructure, data, permissions, DNS, quotas, and runbooks ready.
- Test failure through game days and improve from observed evidence.

Prepared for Muhammad Khalid Khan.
