# AWS Regions, Availability Zones, and Edge Locations — Study Notes

## Introduction

AWS global infrastructure consists of geographic areas and data centres located around the world. Three important concepts help explain this infrastructure:

- AWS Region
- Availability Zone, or AZ
- Edge Location

```text
AWS Global Infrastructure
        │
        ├── Regions
        │     └── Availability Zones
        │            └── Data Centres
        │
        └── Edge Locations
```

---

## 1. What is an AWS Region?

**An AWS Region is a separate geographic area** in which AWS provides multiple data centres and services.

### Region examples

- `us-east-1` — Northern Virginia
- `us-east-2` — Ohio
- `us-west-2` — Oregon
- `eu-west-1` — Ireland
- `ap-south-1` — Mumbai

Each Region is logically and physically separated from other Regions.

### Simple example

If you create an EC2 instance in `us-east-1`, it does not automatically become available in `us-west-2`.

To operate the workload in another Region, you may need to:

- deploy the resources again;
- replicate the data;
- configure networking;
- implement a traffic-routing mechanism.

## How should you select a Region?

You should not select an AWS Region based only on the nearest location. Consider the following factors.

### 1. Compliance

Does the organization or industry require data to be stored in a particular country or location?

Healthcare, banking, and government organizations may have strict compliance requirements.

### 2. Data residency

Does customer data legally need to remain inside a particular country or geographic area?

If the data must remain within the United States, you need to select a suitable US Region.

### 3. User latency

The closer the Region is to the users, the lower the network delay will generally be.

```text
Region closer to users → Lower latency → Better response time
```

### 4. Service availability

Not every AWS service or feature is available in every Region. Some new services are initially launched in selected Regions.

Before deployment, confirm that the required service and feature are available in the selected Region.

### 5. Pricing

The price of the same AWS service can differ between Regions.

Do not consider the lowest price alone. Also evaluate latency, compliance, service availability, and data-transfer costs.

---

## 2. What is an Availability Zone?

**An Availability Zone, or AZ, is an isolated infrastructure location inside an AWS Region.**

An AZ can consist of one or more physically separate data centres.

### Example

```text
Region: us-east-1
├── us-east-1a
├── us-east-1b
├── us-east-1c
└── Additional AZs
```

### Why are AZs isolated?

Each AZ is designed to be physically separate from the other AZs in its Region. AZs can have independent systems such as:

- Power supply
- Cooling
- Physical security
- Network infrastructure

The purpose of this isolation is to reduce the chance that an infrastructure failure in one AZ will affect other AZs.

At the same time, AZs within a Region are connected through high-bandwidth, low-latency private networking. This connectivity allows applications to distribute resources across multiple AZs.

### Important point about AZ-name mapping

`us-east-1a` does not necessarily represent the same physical AZ in every AWS account. AWS can map AZ letters differently between accounts.

When resources from multiple AWS accounts must be placed in the same physical AZ, the **AZ ID** provides a more reliable identifier.

---

## 3. What is a data centre?

A data centre is a physical building or facility containing infrastructure such as:

- Physical servers
- Storage devices
- Network equipment
- Power systems
- Cooling systems
- Physical security controls

The relationship is:

```text
One Region
   └── Multiple Availability Zones
          └── One or more data centres in each AZ
```

Customers do not normally select an individual data centre. They select a Region and, for certain resources, an Availability Zone.

---

## 4. What is an Edge Location?

**An Edge Location is an AWS network point that brings content and network services closer to end users.**

An Edge Location is not a Region or an Availability Zone.

Its primary purpose is not to host a complete application infrastructure. Instead, it processes or delivers content and network requests closer to users.

### Common AWS services that use edge locations

- Amazon CloudFront
- Amazon Route 53
- AWS Global Accelerator
- AWS Shield

## CloudFront example

Suppose a website's original content is stored in an S3 bucket in the `us-east-1` Region, while a user is located in Chicago.

CloudFront can cache frequently requested content at a nearby Edge Location.

```text
Without CloudFront:

Chicago user → AWS Region → Content


With CloudFront:

Chicago user → Nearby Edge Location → Cached content
```

This can:

- reduce latency;
- deliver content more quickly;
- reduce the load on the origin server;
- improve the user experience.

### Important point

An Edge Location is generally not a replacement for a complete EC2 application environment. It is used for edge services such as content delivery, DNS resolution, traffic acceleration, and security.

---

## Difference between a Region, AZ, and Edge Location

| Feature | Region | Availability Zone | Edge Location |
|---|---|---|---|
| Meaning | Separate geographic area | Isolated infrastructure location inside a Region | AWS network point close to users |
| Contains | Multiple AZs | One or more data centres | Edge-service infrastructure |
| Main purpose | Host workloads and data in a geographic area | High availability and fault isolation | Content delivery and network acceleration |
| Example | `us-east-1` | `us-east-1a` | Nearby CloudFront location |
| Common use | EC2, VPC, RDS, and Regional services | Subnets and AZ-specific resources | CloudFront, Route 53, and Global Accelerator |

---

## Why is a VPC Regional?

An Amazon VPC is a **Regional resource**. This means that one VPC can cover multiple Availability Zones within the selected Region.

### Example

```text
Region: us-east-1
└── VPC: 10.0.0.0/16
    ├── AZ: us-east-1a
    │   └── Subnet: 10.0.1.0/24
    └── AZ: us-east-1b
        └── Subnet: 10.0.2.0/24
```

The VPC covers both AZs, but each subnet exists inside only one AZ.

### Important rule

```text
VPC    = Regional
Subnet = One Availability Zone
```

A subnet cannot extend across two AZs.

To deploy an application across two AZs, you must create a separate subnet in each AZ.

---

## Risk of a Single-AZ design

Suppose every application resource is deployed only in `us-east-1a`:

```text
us-east-1a
├── Web server
├── Application server
└── Database
```

If that AZ becomes unavailable, the entire application may become unavailable.

In this design, the AZ can become a **single point of failure**.

---

## What is a Multi-AZ design?

In a Multi-AZ design, application resources are distributed across at least two Availability Zones.

```text
                   Application Load Balancer
                             │
                ┌────────────┴────────────┐
                │                         │
        AZ: us-east-1a             AZ: us-east-1b
        ├── Web server             ├── Web server
        └── App server             └── App server
                │                         │
                └────────────┬────────────┘
                             │
                      Multi-AZ database
```

If one AZ becomes unavailable, the Load Balancer can direct traffic to healthy resources in the other AZ.

### Benefits of a Multi-AZ design

- High availability
- Fault isolation
- Better application resilience
- Less interruption during maintenance
- Protection against an AZ failure

### Important clarification

Creating two EC2 instances is not enough by itself. If both instances are located in the same AZ, the architecture is not Multi-AZ.

A correct design places them in separate AZs:

```text
EC2 instance 1 → AZ-A
EC2 instance 2 → AZ-B
```

---

## Difference between Multi-AZ and Multi-Region

### Multi-AZ

The application is deployed across multiple AZs within one Region.

```text
Region: us-east-1
├── AZ-A
└── AZ-B
```

This design provides protection against an AZ-level failure.

### Multi-Region

The application is deployed across two or more geographic Regions.

```text
Region 1: us-east-1
Region 2: us-west-2
```

This design can address a Region-level disaster, geographic disruption, or latency for global users.

| Feature | Multi-AZ | Multi-Region |
|---|---|---|
| Deployment | Multiple AZs in one Region | Multiple Regions |
| Protection | AZ failure | Regional disaster |
| Complexity | Relatively lower | Higher |
| Cost | Relatively lower | Higher |
| Data replication | Within one Region | Between Regions |
| Common purpose | High availability | Disaster recovery or global availability |

---

## Why is a Multi-Region design more complex?

In a Multi-Region architecture, you may need to manage:

- Cross-Region data replication
- Data consistency
- DNS-based traffic routing
- Application deployment in every Region
- Failover testing
- Synchronization of secrets and configurations
- Cross-Region data-transfer charges
- Monitoring across multiple Regions
- Recovery procedures
- Higher infrastructure costs

For this reason, not every application needs a Multi-Region architecture. The decision should be based on business requirements, **Recovery Time Objective (RTO)**, **Recovery Point Objective (RPO)**, and budget.

---

## Recommended approach for high availability

For a basic production application:

1. Select a suitable AWS Region.
2. Use at least two Availability Zones.
3. Create a separate subnet in each AZ.
4. Distribute application instances across multiple AZs.
5. Use an Application Load Balancer.
6. Configure the Auto Scaling group to use multiple AZs.
7. Consider an appropriate Multi-AZ option for the database.
8. Create backup and disaster-recovery plans.
9. Test failover regularly.

---

## Common misunderstandings

### Misunderstanding 1: A Region and an AZ are the same thing

No. A Region is a geographic area, while an AZ is an isolated infrastructure location inside that Region.

### Misunderstanding 2: One subnet can cover multiple AZs

No. Each subnet belongs to exactly one Availability Zone.

### Misunderstanding 3: Two EC2 instances automatically create a Multi-AZ design

No. The instances must be placed in different AZs.

### Misunderstanding 4: An Edge Location is a small AWS Region

No. An Edge Location is intended to provide content delivery, DNS, traffic acceleration, and other edge services.

### Misunderstanding 5: Multi-AZ provides complete protection from a Regional disaster

Multi-AZ improves protection against AZ failure within one Region. Addressing the failure of an entire Region may require an appropriate Multi-Region or disaster-recovery strategy.

---

## Interview-ready answer

> An AWS Region is a separate geographic area containing multiple isolated Availability Zones. An Availability Zone consists of one or more data centres with independent infrastructure and low-latency connectivity to other AZs in the same Region. Edge locations are points closer to users that support services such as CloudFront, Route 53, and Global Accelerator. A VPC is Regional, but each subnet belongs to only one Availability Zone. Deploying an application across at least two AZs improves high availability, while Multi-Region architecture can provide protection against Regional failures at greater cost and complexity.

## One-line summary

- **Region:** A separate geographic area for running workloads.
- **Availability Zone:** An isolated infrastructure location inside a Region.
- **Data centre:** A physical facility containing servers and supporting equipment.
- **Edge Location:** A content-delivery and network-service point close to users.
- **Multi-AZ:** Workload deployment across multiple AZs within one Region.
- **Multi-Region:** Workload deployment across multiple geographic Regions.

## Quick memory formula

```text
Region = Geographic area
AZ     = Isolated location inside a Region
Subnet = One AZ only
Edge   = Delivery point closer to users
```

## Final takeaway

- A Region determines the geographic area in which a workload runs.
- Availability Zones provide fault isolation within a Region.
- Edge Locations bring content and network services closer to users.
- A VPC can cover multiple AZs within the selected Region.
- Every subnet belongs to only one AZ.
- Multi-AZ architecture improves high availability.
- Multi-Region architecture can provide greater resilience, but it also increases cost and complexity.
