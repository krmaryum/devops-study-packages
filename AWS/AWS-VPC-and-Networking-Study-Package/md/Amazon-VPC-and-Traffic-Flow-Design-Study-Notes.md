# Amazon VPC and Traffic-Flow Design — Study Notes

## 1. What is Amazon VPC?

**Amazon VPC — Virtual Private Cloud — is a logically isolated virtual network inside AWS.**

In simple terms, a VPC is your private network area inside the AWS Cloud. You can deploy EC2 instances, load balancers, databases, and other supported AWS resources inside it.

Within a VPC, you decide:

- What IP address range will the network use?
- How many public and private subnets are required?
- In which Availability Zones will resources run?
- Who can connect from the internet?
- How will private resources reach the internet?
- Where should traffic be routed?
- Which protocols and ports should be allowed?
- How will the VPC connect to an on-premises network?
- How will DNS names be resolved?

## A simple VPC analogy

Think of a VPC as a secured residential community:

| VPC component | Residential-community example |
|---|---|
| VPC | The entire secured community |
| Subnet | One block inside the community |
| Route table | Roads and direction signs |
| Internet Gateway | Main gate leading to the internet |
| NAT Gateway | Controlled exit for a private block |
| Security Group | Security guard for each building |
| Network ACL | Entry and exit checkpoint for the entire block |

Inside this community, you decide which blocks are public, which are private, and which path each type of traffic should follow.

---

## What does logically isolated mean?

Logically isolated means that your VPC is logically separated from the networks of other AWS customers.

You configure items such as:

- CIDR ranges
- Subnets
- Route tables
- Gateways
- Security Groups
- Network ACLs
- DNS settings
- VPC endpoints
- Hybrid connectivity

Example:

```text
VPC CIDR: 10.0.0.0/16
```

You can divide this VPC range into smaller subnet ranges:

```text
10.0.1.0/24 → Public subnet in AZ-A
10.0.2.0/24 → Private application subnet in AZ-A
10.0.3.0/24 → Public subnet in AZ-B
10.0.4.0/24 → Private application subnet in AZ-B
```

---

## VPC hierarchy — Mermaid diagram


```mermaid
flowchart TB
    USERS["👥 Internet Users"]
    AWS_S3["🪣 Amazon S3"]

    subgraph REGION["🌎 AWS Region: us-east-1"]
        direction TB

        subgraph VPC["☁️ VPC: 10.0.0.0/16"]
            direction TB

            IGW["🌐 Internet Gateway"]
            ALB["⚖️ Application Load Balancer<br/>HTTPS: TCP 443"]

            subgraph AZA["🏢 Availability Zone A"]
                direction TB

                subgraph PUBA["Public Subnet<br/>10.0.1.0/24"]
                    ALBA["⚖️ ALB Node"]
                    NATA["↗️ NAT Gateway A"]
                end

                subgraph APPSA["Private App Subnet<br/>10.0.2.0/24"]
                    APP1["🖥️ Application EC2-A"]
                end
            end

            subgraph AZB["🏢 Availability Zone B"]
                direction TB

                subgraph PUBB["Public Subnet<br/>10.0.3.0/24"]
                    ALBB["⚖️ ALB Node"]
                    NATB["↗️ NAT Gateway B"]
                end

                subgraph APPSB["Private App Subnet<br/>10.0.4.0/24"]
                    APP2["🖥️ Application EC2-B"]
                end
            end

            S3EP["🔐 S3 Gateway VPC Endpoint"]

            IGW --> ALB
            ALB --> ALBA
            ALB --> ALBB

            ALBA -->|"App traffic"| APP1
            ALBB -->|"App traffic"| APP2

            APP1 -->|"Outbound internet"| NATA
            APP2 -->|"Outbound internet"| NATB

            NATA --> IGW
            NATB --> IGW

            APP1 -->|"Private S3 access"| S3EP
            APP2 -->|"Private S3 access"| S3EP
        end
    end

    USERS -->|"HTTPS 443"| IGW
    S3EP --> AWS_S3

    style REGION fill:#172554,stroke:#60a5fa,stroke-width:4px,color:#ffffff
    style VPC fill:#164e63,stroke:#22d3ee,stroke-width:4px,color:#ffffff

    style AZA fill:#3b0764,stroke:#c084fc,stroke-width:3px,color:#ffffff
    style AZB fill:#3b0764,stroke:#c084fc,stroke-width:3px,color:#ffffff

    style PUBA fill:#14532d,stroke:#4ade80,stroke-width:3px,color:#ffffff
    style PUBB fill:#14532d,stroke:#4ade80,stroke-width:3px,color:#ffffff

    style APPSA fill:#1e3a8a,stroke:#60a5fa,stroke-width:3px,color:#ffffff
    style APPSB fill:#1e3a8a,stroke:#60a5fa,stroke-width:3px,color:#ffffff

    classDef gateway fill:#9a3412,stroke:#fb923c,stroke-width:3px,color:#ffffff
    classDef loadBalancer fill:#6b21a8,stroke:#d8b4fe,stroke-width:3px,color:#ffffff
    classDef application fill:#1d4ed8,stroke:#93c5fd,stroke-width:3px,color:#ffffff
    classDef endpoint fill:#115e59,stroke:#5eead4,stroke-width:3px,color:#ffffff
    classDef external fill:#374151,stroke:#d1d5db,stroke-width:3px,color:#ffffff

    class IGW,NATA,NATB gateway
    class ALB,ALBA,ALBB loadBalancer
    class APP1,APP2 application
    class S3EP endpoint
    class USERS,AWS_S3 external
```


This diagram demonstrates two important rules:

```text
VPC    = Regional
Subnet = One Availability Zone only
```

A VPC can contain subnets in multiple Availability Zones within its selected Region. However, AWS does not automatically create a subnet in every AZ. You must create a separate subnet in each required AZ.

A single subnet cannot extend across multiple Availability Zones.

---

# Important VPC components

## 1. CIDR block

A CIDR block defines the IP address range of the VPC.

Example:

```text
10.0.0.0/16
```

When planning CIDR ranges, consider:

- How many resources will be deployed?
- How much future growth is expected?
- How many subnets are needed?
- Will the range overlap with an on-premises network?
- Will the VPC connect to other VPCs through peering or a Transit Gateway?

### The problem with CIDR overlap

Suppose the VPC and on-premises network use the same CIDR:

```text
VPC CIDR:         10.0.0.0/16
On-premises CIDR: 10.0.0.0/16
```

Overlapping addresses make routing ambiguous. The network may not be able to determine whether `10.0.1.10` belongs to the VPC or the on-premises network. Plan non-overlapping CIDR ranges before creating connectivity.

---

## 2. Public subnet

A public subnet is a subnet whose associated route table contains a route to an Internet Gateway.

```text
Destination: 0.0.0.0/0
Target:      Internet Gateway
```

Placing a resource in a public subnet does not automatically make it internet-accessible.

An EC2 instance generally also needs:

- A public IPv4 address or Elastic IP
- A route to the Internet Gateway
- A Security Group rule allowing the required inbound traffic
- Network ACL rules permitting the traffic
- An application listening on the correct port

Resources commonly placed in public subnets include:

- Internet-facing Application Load Balancers
- NAT Gateways
- Bastion hosts, when required by the architecture
- Public-facing network appliances

---

## 3. Private subnet

A private subnet does not have a direct default route to an Internet Gateway in its associated route table.

Resources commonly placed in private subnets include:

- Application servers
- Internal services
- Databases
- Cache servers
- Backend systems

A resource in a private subnet is not directly reachable from the internet.

If a private EC2 instance needs outbound internet access to download updates, a NAT Gateway can be used.

---

## Public and private traffic flow — Mermaid diagram

```mermaid
flowchart TB
    USER["Internet User"] -->|"HTTPS TCP 443"| IGW["Internet Gateway"]
    IGW --> ALB["Application Load Balancer<br/>Public Subnets"]
    ALB -->|"Application Port"| APP1["App EC2<br/>Private Subnet AZ-A"]
    ALB -->|"Application Port"| APP2["App EC2<br/>Private Subnet AZ-B"]
    APP1 --> NAT1["NAT Gateway<br/>Public Subnet AZ-A"]
    APP2 --> NAT2["NAT Gateway<br/>Public Subnet AZ-B"]
    NAT1 --> IGW
    NAT2 --> IGW
    IGW --> INTERNET["Internet Services<br/>Updates and APIs"]
```

The diagram shows two different flows:

1. An internet user initiates an inbound connection to the Application Load Balancer.
2. Private application servers initiate outbound internet connections through NAT Gateways.

An internet user cannot initiate a new direct connection to a private EC2 instance through a NAT Gateway.

---

## 4. Route table

A route table determines where network traffic should be directed.

Each route contains two important fields:

- **Destination:** Where is the traffic going?
- **Target:** Through which component should the traffic be sent?

| Destination | Target | Meaning |
|---|---|---|
| `10.0.0.0/16` | `local` | Communication inside the VPC |
| `0.0.0.0/0` | Internet Gateway | Public IPv4 internet traffic |
| `0.0.0.0/0` | NAT Gateway | Outbound IPv4 traffic from a private subnet |
| On-premises CIDR | VPN or Transit Gateway target | Traffic for the on-premises network |

### Local route

Every VPC route table automatically contains a local route for the VPC CIDR.

```text
10.0.0.0/16 → local
```

This route makes routing between VPC subnets possible. Security Groups, NACLs, host firewalls, and application configuration must also allow the traffic before communication can succeed.

---

## 5. Internet Gateway

An Internet Gateway, or IGW, provides internet connectivity for a VPC.

```text
Internet → Internet Gateway → Public-subnet resource
```

Important points:

- The IGW is attached to the VPC.
- The public subnet's route table must contain a route to the IGW.
- An EC2 instance must have a public IPv4 address or Elastic IP.
- Security Groups and Network ACLs must permit the traffic.
- The application must listen on the required port.

Attaching an Internet Gateway alone does not make an EC2 instance public.

---

## 6. NAT Gateway

A NAT Gateway provides outbound internet access to resources in private subnets without allowing unsolicited direct inbound connections from the internet to those resources.

```text
Private EC2 → NAT Gateway → Internet Gateway → Internet
```

A private EC2 instance can use this path to:

- download operating-system updates;
- access package repositories;
- call external APIs.

### High-availability consideration

A NAT Gateway is created in a specific Availability Zone. A production Multi-AZ design commonly uses a separate NAT Gateway in each AZ and routes each private subnet to the NAT Gateway in the same AZ.

This approach can improve availability and avoid unnecessary cross-AZ traffic, but it also increases cost.

---

## 7. Security Group

A Security Group is a resource-level virtual firewall.

Security Groups:

- are **stateful**;
- support allow rules only;
- are associated with network interfaces and supported resources such as EC2, ALB, and RDS.

### What does stateful mean?

If a Security Group permits an inbound request to reach a resource, the response traffic for that connection is automatically allowed.

Example:

```text
Inbound:
Protocol: TCP
Port:     443
Source:   0.0.0.0/0
```

This rule allows IPv4 internet users to initiate HTTPS connections on TCP port `443`.

### Least-privilege application rule

Instead of allowing the entire internet to reach application EC2 instances on port `8080`, allow only the Load Balancer's Security Group:

```text
Application EC2 inbound:
Protocol: TCP
Port:     8080
Source:   ALB Security Group
```

---

## 8. Network ACL

A Network ACL, or NACL, is a subnet-level traffic filter.

A Network ACL:

- is **stateless**;
- supports both allow and deny rules;
- evaluates inbound and outbound directions separately;
- processes rules according to their rule numbers.

### What does stateless mean?

If inbound traffic is allowed, the response traffic is not automatically allowed. The required outbound return traffic must also be permitted.

## Security Group and NACL placement — Mermaid diagram

```mermaid
flowchart LR
    TRAFFIC["Network Traffic"] --> NACL["Network ACL<br/>Subnet Boundary<br/>Stateless"]
    NACL --> SUBNET["Subnet"]
    SUBNET --> SG["Security Group<br/>Resource or ENI Level<br/>Stateful"]
    SG --> RESOURCE["EC2, ALB, or RDS"]
```

## Security Group versus Network ACL

| Feature | Security Group | Network ACL |
|---|---|---|
| Applied to | Resource/network interface | Subnet |
| Type | Stateful | Stateless |
| Rules | Allow only | Allow and deny |
| Rule processing | All rules are evaluated together | Processed in rule-number order |
| Return traffic | Automatically allowed for an allowed connection | Separate rules are required |
| Primary role | Resource-level protection | Subnet-boundary filtering |

---

## 9. VPC DNS

Applications should not depend only on IP addresses. DNS helps resources locate destinations by name.

Examples:

```text
api.example.com
db.internal.example.com
```

Important DNS features and settings in a VPC environment can include:

- DNS resolution support
- DNS hostnames
- Route 53 private hosted zones
- Route 53 Resolver
- Hybrid DNS forwarding

When designing the network, determine:

- Who will resolve the DNS name?
- Is the name public or private?
- How will on-premises and AWS DNS systems communicate?
- How will the DNS record behave during failover?
- What should the DNS TTL be?

---

## 10. VPC Endpoint

A VPC Endpoint can provide private connectivity from VPC resources to supported AWS services without sending the traffic through the public internet or a NAT Gateway.

```text
Private EC2 → VPC Endpoint → Amazon S3
```

Possible benefits include:

- Traffic can avoid the public internet.
- NAT Gateway usage or data processing can be reduced.
- The security posture can be improved.
- Cost can be reduced for certain access patterns.

When using an endpoint, consider the endpoint type, endpoint policy, route tables, DNS, Security Groups, and destination-service permissions.

---

# Begin network design with traffic flows, not service names

This is an important design principle.

A poor starting point is:

> I want to use an ALB, NAT Gateway, and Transit Gateway.

A better starting point is:

> How will users reach the application, how will the application connect to the database, and how will private servers reach AWS services or the internet?

Define each required traffic flow first. Then select the AWS services and controls needed to support that flow.

## Traffic-flow design sequence — Mermaid diagram

```mermaid
flowchart LR
    A["1. Initiator<br/>Who starts the connection?"] --> B["2. Destination<br/>Where is the traffic going?"]
    B --> C["3. Protocol and Port<br/>TCP, UDP, 443, 5432?"]
    C --> D["4. DNS Name<br/>Public or private?"]
    D --> E["5. Trust Boundary<br/>Where does the security level change?"]
    E --> F["6. Availability<br/>Single-AZ, Multi-AZ, or Multi-Region?"]
    F --> G["Select AWS Services and Controls"]
```

---

# Questions to answer for every traffic flow

## 1. Who initiates the connection?

Identify which side starts the communication.

Examples:

- An internet user initiates a connection to a web application.
- An application server initiates a connection to a database.
- A private EC2 instance initiates a connection to a software repository.
- An on-premises server initiates a connection to an AWS application.
- A monitoring system checks an application endpoint.

Knowing the initiator makes it easier to design inbound and outbound rules correctly.

## 2. What are the source and destination?

Clearly identify the source and destination for every flow.

```text
Source:      Internet users
Destination: Application Load Balancer
```

Another example:

```text
Source:      Application servers
Destination: RDS database
```

“The application needs networking” is too general. It is difficult to create secure rules without an exact source and destination.

## 3. What are the protocol and port?

Determine the communication protocol and destination port.

| Traffic | Protocol | Port |
|---|---:|---:|
| HTTPS | TCP | 443 |
| HTTP | TCP | 80 |
| SSH | TCP | 22 |
| PostgreSQL | TCP | 5432 |
| MySQL | TCP | 3306 |
| DNS | UDP/TCP | 53 |

Allow only the required protocol and port.

Example:

```text
Application server → RDS
Protocol: TCP
Port:     5432
```

Allowing only the application Security Group to reach the database on port `5432` is safer than allowing `0.0.0.0/0`.

## 4. What is the DNS name?

Which DNS name will the application use to reach the destination?

```text
api.example.com
db.internal.example.com
```

Important DNS-design questions include:

- Is a public or private DNS record required?
- To which service will the record point?
- Will the Load Balancer's DNS name be used?
- Where should the name resolve during failover?
- Can on-premises clients resolve the private AWS name?

## 5. Where is the trust boundary?

A trust boundary is a point where the security level, network zone, ownership, or administrative control changes.

Examples:

```text
Internet → Public Load Balancer
Public tier → Private application tier
Application tier → Database tier
AWS VPC → On-premises network
One AWS account → Another AWS account
```

At every trust boundary, evaluate:

- Is authentication required?
- Is encryption required?
- Which ports should be allowed?
- Where should activity be logged?
- Is traffic inspection required?
- What is the least-privilege rule?

## 6. How much availability is required?

The network design should meet the business availability requirement.

Questions include:

- Must the application tolerate the failure of one AZ?
- Must it survive a Region-level disaster?
- How much downtime is acceptable?
- What is the Recovery Time Objective, or RTO?
- What is the Recovery Point Objective, or RPO?
- Will failover be automatic or manual?
- Is the cost of duplicate components acceptable?

High availability commonly involves:

- Multiple Availability Zones
- Separate subnets in each AZ
- Load balancing
- Auto Scaling
- Redundant network paths
- An appropriate Multi-AZ database configuration
- Health checks
- Tested failover procedures

---

# Practical traffic-flow examples

## Example 1 — Internet user to web application

Requirement:

> Users must access the application from the internet over HTTPS.

```text
Internet user
      │ HTTPS — TCP 443
      ▼
Internet Gateway
      ▼
Application Load Balancer
      │ Application port
      ▼
Private application servers
```

Possible design:

- Internet-facing ALB in public subnets
- Application servers in private subnets
- Inbound TCP `443` allowed on the ALB Security Group
- Application port allowed only from the ALB Security Group to the application Security Group
- At least two AZs for high availability
- HTTPS certificate on the ALB

The application EC2 instances do not need to be exposed directly to the internet.

## Example 2 — Application to database

Requirement:

> Application servers must connect to an RDS PostgreSQL database.

```text
Application EC2 → TCP 5432 → RDS PostgreSQL
```

Recommended rule:

```text
RDS Security Group
Protocol: TCP
Port:     5432
Source:   Application Security Group
```

Poor rule:

```text
TCP 5432 from 0.0.0.0/0
```

The poor rule can expose the database to unnecessary sources.

## Example 3 — Private EC2 to the internet

Requirement:

> A private EC2 instance must download operating-system updates.

```text
Private EC2
      ▼
Private-subnet route table
      ▼
NAT Gateway
      ▼
Internet Gateway
      ▼
Software repository
```

Important points:

- The EC2 instance initiates the outbound connection.
- The internet cannot initiate a new direct inbound connection to the private EC2 instance through the NAT Gateway.
- The NAT Gateway is placed in a public subnet.
- The private subnet's default route points to the NAT Gateway.

## Example 4 — Private EC2 to Amazon S3

Requirement:

> A private EC2 instance must access an S3 bucket.

### Option 1 — NAT Gateway path

```text
Private EC2 → NAT Gateway → Amazon S3 public endpoint
```

### Option 2 — VPC Endpoint path

```text
Private EC2 → S3 VPC Endpoint → Amazon S3
```

If the requirement is only to reach S3, a suitable VPC Endpoint can provide private connectivity and avoid the NAT path.

When selecting the design, consider the endpoint type, endpoint policy, routes, DNS, access pattern, availability, and cost.

---

# Highly available VPC architecture — Mermaid diagram

```mermaid
flowchart TB
    USERS["Internet Users"] --> IGW["Internet Gateway"]
    IGW --> ALB["Application Load Balancer<br/>Public subnets in two AZs"]

    subgraph VPC["VPC 10.0.0.0/16"]
        subgraph AZA["Availability Zone A"]
            PUBA["Public Subnet"]
            APPA["Private App Subnet<br/>EC2/App"]
            DBA["Private DB Subnet"]
        end

        subgraph AZB["Availability Zone B"]
            PUBB["Public Subnet"]
            APPB["Private App Subnet<br/>EC2/App"]
            DBB["Private DB Subnet"]
        end

        ALB --> APPA
        ALB --> APPB
        APPA --> RDS["RDS Multi-AZ"]
        APPB --> RDS
        DBA --- RDS
        DBB --- RDS
    end
```

In this architecture:

- The VPC is Regional.
- Each subnet belongs to only one AZ.
- The Load Balancer uses multiple AZs.
- Application servers run in private subnets.
- The database uses private DB subnets.
- The application is better protected from an AZ failure.

---

# Traffic-flow documentation template

Complete a table like this for every required connection:

| Field | Example |
|---|---|
| Flow name | User to web application |
| Initiator | Internet user |
| Source | Public internet |
| Destination | Application Load Balancer |
| Protocol | TCP |
| Port | 443 |
| DNS name | `app.example.com` |
| Trust boundary | Internet to AWS VPC |
| Encryption | TLS |
| Authentication | Application login |
| Availability | At least two AZs |
| Logging | ALB access logs and WAF logs |
| Security control | ALB Security Group and AWS WAF |

Application-to-database example:

| Field | Example |
|---|---|
| Flow name | Application to database |
| Initiator | Application server |
| Source | Application Security Group |
| Destination | RDS Security Group |
| Protocol | TCP |
| Port | 5432 |
| DNS name | RDS endpoint |
| Trust boundary | Application tier to data tier |
| Encryption | TLS |
| Authentication | Database credentials or supported IAM authentication |
| Availability | Multi-AZ database |
| Logging | Database and application logs |
| Security control | Least-privilege Security Group rule |

---

# Logical order for network troubleshooting

If a connection is not working, check the following in order:

1. Is the source application sending the request?
2. Does the destination DNS name resolve to the correct IP address or endpoint?
3. Is the destination service listening on the required port?
4. Does the subnet route table contain the correct route?
5. Is the required Internet Gateway, NAT Gateway, Transit Gateway, VPN, or endpoint configured correctly?
6. Do the Security Groups allow the traffic?
7. Do the Network ACLs allow both inbound and outbound traffic?
8. Does the operating-system firewall allow the traffic?
9. Are application-level authentication and TLS configured correctly?
10. Is a valid return path available?
11. Do VPC Flow Logs, application logs, or service logs show a rejection or error?

---

# Common misunderstandings

## Misunderstanding 1: A VPC belongs to only one AZ

Incorrect. A VPC is a Regional resource and can contain subnets in multiple AZs within the selected Region.

## Misunderstanding 2: A subnet can span multiple AZs

Incorrect. Each subnet belongs to only one Availability Zone.

## Misunderstanding 3: Every resource in a public subnet is automatically public

Incorrect. Internet connectivity requires the correct route, public IP address, Security Group, NACL, and running service configuration.

## Misunderstanding 4: A Security Group and NACL are the same

Incorrect. A Security Group is a stateful resource-level control, while a NACL is a stateless subnet-level control.

## Misunderstanding 5: A NAT Gateway provides inbound internet access

Incorrect. A NAT Gateway supports connections initiated by private resources. It does not forward unsolicited inbound internet connections to those resources.

## Misunderstanding 6: Using more AWS networking services always creates a better design

Incorrect. A better design is the simplest suitable architecture that satisfies the required traffic flows, security, availability, performance, and cost requirements.

---

# Interview-ready answer

> Amazon VPC is a logically isolated virtual network in an AWS Region. It allows customers to define IP address ranges, subnets, route tables, gateways, DNS settings, and network security controls. A VPC is Regional, while each subnet belongs to a single Availability Zone. Good VPC design begins with traffic flows: who initiates each connection, its source and destination, the required protocol and port, DNS requirements, trust boundaries, and availability targets. AWS services should then be selected to satisfy those flows securely and reliably.

# Quick memory formula

```text
VPC            = Regional virtual network
Subnet         = One AZ
Route table    = Traffic direction
IGW            = Public internet path
NAT Gateway    = Private-subnet outbound internet path
Security Group = Stateful resource firewall
NACL           = Stateless subnet filter
VPC Endpoint   = Private path to supported AWS services
```

# Final takeaway

- A VPC is your logically isolated Regional network inside AWS.
- A CIDR block defines the VPC's IP address range.
- Subnets divide the VPC into smaller AZ-specific networks.
- Route tables determine traffic paths.
- Gateways provide external connectivity.
- Security Groups and NACLs control traffic.
- DNS helps resources locate destinations by name.
- VPC Endpoints can provide private connectivity to supported AWS services.
- Secure network design should always begin with clearly documented traffic flows.

## Mermaid note

GitHub renders Mermaid diagrams directly. If a Markdown viewer does not support Mermaid, the fenced `mermaid` blocks may appear as source code; the rest of the notes will remain readable.
