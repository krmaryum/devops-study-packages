# AWS VPC Networking: Public vs. Private Subnets Study Guide

## 1. Overview & Core Concepts

A **Virtual Private Cloud (VPC)** is an isolated virtual network dedicated to your AWS account. It closely resembles a traditional network that you'd operate in your own data center, with the benefits of using AWS's scalable infrastructure.

### Key Components
* **CIDR Block:** The IP range assigned to the VPC (e.g., `10.0.0.0/16` providing 65,536 IP addresses).
* **Subnets:** Sub-ranges of IP addresses within a VPC allocated to a specific Availability Zone (AZ).
* **Virtual Router:** An implicit, highly available software router built into the VPC fabric that manages traffic routing between subnets, gateways, and interfaces.

---

## 2. What Makes a Subnet "Public" or "Private"?

The fundamental distinction between a public subnet and a private subnet comes down to **Route Table Configuration** and **Internet Connectivity**.

```
                           ┌──────────────────────────────┐
                           │    Internet Gateway (IGW)    │
                           └──────────────┬───────────────┘
                                          │
                   ┌──────────────────────┴──────────────────────┐
                   │               VPC Virtual Router            │
                   └──────────────┬──────────────────────┬───────┘
                                  │                      │
                      ┌───────────┴───────────┐  ┌───────┴───────────┐
                      │ Public Route Table    │  │ Private Route Table │
                      │ 0.0.0.0/0 -> IGW      │  │ 0.0.0.0/0 -> NAT    │
                      └───────────┬───────────┘  └───────┬───────────┘
                                  │                      │
                     ┌────────────┴───────────┐ ┌────────┴───────────┐
                     │     Public Subnet      │ │    Private Subnet    │
                     │  (e.g., Web Servers)   │ │ (e.g., Databases)  │
                     └────────────────────────┘ └────────────────────┘
```

### Comparison Matrix

| Feature | Public Subnet | Private Subnet |
| :--- | :--- | :--- |
| **Route to Internet (`0.0.0.0/0`)** | Directly points to an **Internet Gateway (IGW)**. | Points to a **NAT Gateway** (or NAT Instance), or has no route to the internet. |
| **Public IP Auto-Assign** | Typically Enabled (`Auto-assign public IPv4 = Yes`). | Disabled (`Auto-assign public IPv4 = No`). |
| **Inbound Internet Access** | Allowed (if permitted by Security Groups / NACLs). | **Blocked** (No public IP; IGW cannot reach it directly). |
| **Outbound Internet Access** | Direct through IGW. | Indirect through **NAT Gateway** in a public subnet. |
| **Typical Use Cases** | Web servers, Application Load Balancers (ALBs), API Gateways, Bastion Hosts. | Application backends, Databases (RDS/DynamoDB endpoints), Internal microservices. |

---

## 3. Route Table Configurations

Every subnet in a VPC must be associated with a **Route Table**, which contains a set of rules (routes) determining where network traffic from the subnet is directed.

### 3.1 Public Subnet Route Table (`rtb-public`)

| Destination | Target | Description |
| :--- | :--- | :--- |
| `10.0.0.0/16` | `local` | **Default VPC Local Route:** Enables all subnets in the VPC to communicate internally. Cannot be deleted. |
| `0.0.0.0/0` | `igw-0123456789abcdef0` | **Default Route:** Sends all external/internet-bound traffic to the Internet Gateway. |

### 3.2 Private Subnet Route Table (`rtb-private`)

| Destination | Target | Description |
| :--- | :--- | :--- |
| `10.0.0.0/16` | `local` | **Default VPC Local Route:** Enables communication with public and private subnets inside the VPC. |
| `0.0.0.0/0` | `nat-0123456789abcdef0` | **Outbound Internet Route:** Forwards external traffic to a NAT Gateway located in a Public Subnet. |

---

## 4. Key VPC Gateways Explained

### Internet Gateway (IGW)
* **What it is:** A horizontally scaled, redundant, and highly available VPC component that enables communication between resources in your VPC and the internet.
* **Function:** Performs **1-to-1 NAT (Network Address Translation)** between an instance's private IP and its assigned public IP.
* **Cost:** Free of charge (you only pay for standard AWS data transfer).

### NAT Gateway (Network Address Translation)
* **What it is:** A managed AWS service deployed into a **Public Subnet** to allow resources in a private subnet to connect to the internet or other AWS services, but prevents the internet from initiating a connection with those instances.
* **Function:** Performs **Many-to-1 NAT (Source NAT / SNAT)** using the NAT Gateway’s Elastic IP (EIP).
* **Cost:** Hourly charge + Data processing charge per GB.

---

## 5. End-to-End Traffic Flow Scenarios

### Scenario A: Public Web Request (Client $ightarrow$ Web Server)
1. **Client on Internet** initiates an HTTP/HTTPS request to the Public IP of an EC2 instance in the **Public Subnet**.
2. Request passes through the **Internet Gateway (IGW)**.
3. The IGW translates the destination Public IP to the EC2 instance's **Private IP**.
4. Traffic is evaluated by **Network ACL (Stateless)** and **Security Group (Stateful)**.
5. The EC2 instance receives and processes the request.
6. Return traffic automatically bypasses inbound rules due to Security Group statefulness and returns back to the client through the IGW.

### Scenario B: Private Subnet Software Update (Database $ightarrow$ Internet)
1. Database instance in **Private Subnet** (`10.0.2.15`) needs to download a security patch (`yum update`).
2. It looks up its Route Table rule for `0.0.0.0/0`, which points to `nat-xxxxxx`.
3. The **VPC Virtual Router** routes traffic to the **NAT Gateway** (`10.0.1.50`) residing in the **Public Subnet**.
4. The NAT Gateway substitutes the source IP (`10.0.2.15`) with its allocated **Elastic IP** (`54.x.x.x`).
5. NAT Gateway sends traffic to the **Internet Gateway (IGW)**, which routes it onto the Internet.
6. Internet response returns to the NAT Gateway, which translates the destination back to `10.0.2.15` and routes it through the implicit router back to the database.

### Scenario C: Public $\leftrightarrow$ Private Internal Communication
1. Web server (`10.0.1.10`) in Public Subnet needs to query Database (`10.0.2.20`) in Private Subnet.
2. Web server sends packet to `10.0.2.20`.
3. Route table evaluates `10.0.2.20` against `10.0.0.0/16 local` rule.
4. Traffic is routed **entirely within AWS internal network backbone** via the virtual router.
5. **No Internet Gateway or NAT Gateway is involved.**

---

## 6. VPC Security Layer: Security Groups vs. Network ACLs

AWS uses two distinct layers of defense to secure subnets and instances.

```
 Internet ────► [ Internet Gateway ]
                        │
                        ▼
            [ Network ACL (NACL) ]    <-- Subnet Level (Stateless)
                        │
                        ▼
             [ Security Group (SG) ]  <-- Instance Level (Stateful)
                        │
                        ▼
                   [ EC2 / Database ]
```

| Dimension | Security Group (SG) | Network Access Control List (NACL) |
| :--- | :--- | :--- |
| **Operates at** | Instance / Network Interface (ENI) level | Subnet level |
| **Stateful / Stateless** | **Stateful:** Return traffic is automatically allowed regardless of inbound rules. | **Stateless:** Return traffic must be explicitly allowed by outbound rules. |
| **Rules Support** | Supports **ALLOW** rules only (everything else is implicitly denied). | Supports **ALLOW** and **DENY** rules. |
| **Rule Evaluation** | All rules are evaluated before deciding to allow traffic. | Processed in strict **numerical order** (lowest number first). |
| **Default State** | Denies all inbound, allows all outbound. | Default NACL allows all inbound and outbound traffic. |

---

## 7. AWS Exam & Practical Architecture Cheat Sheet

1. **Reserved IP Addresses:** AWS reserves **5 IP addresses** in every subnet (e.g., in `10.0.0.0/24`, reserved are `10.0.0.0`, `10.0.0.1`, `10.0.0.2`, `10.0.0.3`, and `10.0.0.255`).
2. **High Availability (HA):** NAT Gateways are bound to a single Availability Zone. For Multi-AZ resilience, deploy one NAT Gateway per AZ and associate each private subnet with its local AZ's NAT Gateway.
3. **Private Subnet Internet Access without Public Exposure:** Always use a NAT Gateway or VPC Endpoints (Interface / Gateway Endpoints for AWS services like S3 or DynamoDB).
4. **Subnet Scope:** A subnet spans a **single Availability Zone**; it cannot cross multiple AZs. A VPC, however, spans all AZs in a Region.
