# AWS VPC and Networking — Study Notes

## 1. What Amazon VPC provides

Amazon Virtual Private Cloud (VPC) provides a logically isolated virtual network in AWS. You choose IP ranges, create subnets, control routes, attach gateways, and apply network security controls. A **VPC spans all Availability Zones in one Region**, while every subnet belongs to exactly one Availability Zone.

A nondefault VPC automatically receives a main route table, default network ACL, default security group, and DHCP option set. Internet access, NAT, custom routes, additional security groups, and endpoints are deliberate additions.

VPC design should begin with workload flows: who initiates each connection, destination, protocol, port, DNS name, trust boundary, availability requirement, and expected volume. A diagram without flows is not a network design.

[More Information Click here](./md/Amazon-VPC-and-Traffic-Flow-Design-Study-Notes.md)

## 2. IPv4, IPv6, and CIDR planning

CIDR notation combines an address and prefix length. A smaller prefix number represents a larger network. For example, `10.0.0.0/16` is larger than `10.0.1.0/24`.

Plan addresses before deployment:

- Avoid overlap with other VPCs, on-premises networks, partners, and future acquisitions.
- Allocate space by environment, Region, AZ, and tier.
- Leave room for scaling and managed services.
- Use AWS VPC IP Address Manager (IPAM) when central allocation and auditing are needed.
- Remember that AWS reserves the first four and final IPv4 addresses in each subnet.

A VPC can be IPv4-only or dual stack. IPv4 addresses may be private or public; an Elastic IP is a static public IPv4 address mapped through AWS network infrastructure. IPv6 addresses are globally unique and are not translated by an internet gateway. Security controls and routes remain essential for IPv6.

## 3. Subnets and Availability Zones

A subnet is a CIDR range inside one AZ. Common tiers are:

- **Public subnet:** its route table has a route to an internet gateway. A resource still needs a public IPv4/IPv6 address, permitting security controls, and a listening service to communicate directly with the internet.
- **Private subnet:** no direct route to an internet gateway. IPv4 workloads can initiate internet access through a NAT gateway.
- **Isolated subnet:** no route to the internet; commonly used for databases or tightly restricted services.

Use at least two AZs for production availability. Create equivalent tiers in each AZ, such as public-A, app-A, data-A and public-B, app-B, data-B. Availability depends on application and data design as well as subnet count.

## 4. Route tables and packet routing

Every subnet is associated with exactly one route table, either explicitly or through the VPC's main route table. One route table may serve many subnets. Every route contains a **destination** and **target**.

Common targets include:

- `local` for traffic inside the VPC CIDR.
- Internet gateway (`igw-...`).
- NAT gateway (`nat-...`).
- VPC peering connection (`pcx-...`).
- Transit gateway (`tgw-...`).
- Virtual private gateway.
- Network interface or middlebox endpoint.
- Gateway VPC endpoint.

AWS uses the **most specific matching route**, called longest-prefix match. A `10.20.0.0/16` route is preferred over `0.0.0.0/0` for destinations inside `10.20.0.0/16`. IPv4 and IPv6 routes are separate: `0.0.0.0/0` does not include IPv6, and `::/0` does not include IPv4.

Keep the main route table conservative and explicitly associate subnets with purpose-built tables. Test route changes on a controlled subnet before broad rollout.

## 5. Internet gateways

An internet gateway (IGW) is a horizontally scaled, redundant VPC component that enables communication between a VPC and the internet. Attach one IGW to the VPC and add routes such as `0.0.0.0/0 → igw-id` or `::/0 → igw-id` to public-subnet route tables.

For direct inbound IPv4 connectivity, an instance normally needs:

1. A subnet route to the IGW.
2. A public IPv4 address or Elastic IP.
3. Security group permission.
4. NACL permission in both directions.
5. An application listening on the correct interface and port.
6. A return route.

An IGW route does not automatically make every resource public.

## 6. NAT gateways

A public NAT gateway lets resources in private subnets initiate IPv4 connections to the internet while preventing unsolicited inbound internet connections. It is created in a public subnet, associated with an Elastic IP, and reaches the IGW. Private-subnet route tables point `0.0.0.0/0` to the NAT gateway.

For production resilience, create a NAT gateway in each AZ and route each private subnet to the NAT in the same AZ. A single cross-AZ NAT is a failure and cost concern because traffic depends on one AZ and may incur cross-AZ processing.

A private NAT gateway translates addresses for private connectivity through a Transit Gateway or virtual private gateway; it does not provide internet access through an IGW. NAT gateways have hourly and data-processing charges. Gateway endpoints for S3/DynamoDB and interface endpoints for other services can reduce NAT traffic where appropriate.

## 7. IPv6 egress

IPv6 does not require NAT for internet routing. A public IPv6 resource can route through an IGW when security controls allow it. For outbound-only IPv6 connectivity from private workloads, use an **egress-only internet gateway** with a `::/0` route. DNS64 and NAT64 through a NAT gateway can help IPv6-only workloads reach IPv4-only destinations in supported designs.

Dual-stack applications must be secured and tested on both protocols. An IPv4-only security rule does not protect or enable the equivalent IPv6 flow.

## 8. Security groups

A security group is a **stateful, allow-only** virtual firewall associated with network interfaces and supported resources. Rules contain protocol, port range, and source/destination. There are no deny rules.

Stateful means responses to allowed traffic are automatically permitted, regardless of an opposite-direction rule. Security-group referencing is preferable to changing IP lists for application tiers: for example, the application SG can allow TCP 8080 from the ALB SG, and the database SG can allow TCP 5432 from the application SG.

Best practices:

- Give each tier a dedicated, clearly named SG.
- Restrict management access to approved sources or use Systems Manager Session Manager.
- Avoid SSH/RDP from `0.0.0.0/0` and `::/0`.
- Remove unused rules and broad port ranges.
- Treat outbound rules as part of least privilege.
- Remember that referencing an SG permits traffic from associated network interfaces; it does not copy rules from the referenced SG.

## 9. Network ACLs

A network ACL (NACL) is a **stateless**, subnet-level filter. It has separate numbered inbound and outbound rules, can allow or deny, and evaluates from the lowest rule number until the first match. A subnet uses one NACL; one NACL may protect multiple subnets.

Because NACLs are stateless, return traffic must be explicitly allowed. Client ephemeral ports are especially important. NACLs are useful for coarse subnet guardrails or explicit blocked CIDRs, but complicated rule sets are easy to break. Security groups remain the primary resource-level control.

Default NACLs allow traffic by default. A new custom NACL denies all traffic until rules are added. NACLs do not filter certain AWS-reserved traffic such as the Route 53 Resolver or EC2 metadata service.

## 10. Security group versus NACL

| Feature | Security group | Network ACL |
|---|---|---|
| Scope | ENI/resource | Subnet |
| State | Stateful | Stateless |
| Rule effect | Allow only | Allow and deny |
| Evaluation | All rules collectively | Lowest number, first match |
| Return traffic | Automatically tracked | Must be explicitly allowed |
| Typical use | Workload least privilege | Coarse subnet guardrail |

Both can affect a packet. Passing one control does not bypass the other.

## 11. Elastic network interfaces and IP addresses

An Elastic Network Interface (ENI) is a virtual network card. It has a primary private IP, may have secondary addresses, security groups, a MAC address, and other attributes. Many services, including load balancers and interface endpoints, place ENIs in customer subnets.

Private IPv4 addresses are used inside VPC-connected networks. Public IPv4 addresses are mapped to private addresses and may change when an instance stops/starts unless an Elastic IP is used. An Elastic IP persists until released and may incur charges. DNS records should normally abstract changing addresses.

## 12. DNS in a VPC

AmazonProvidedDNS, also called the Route 53 Resolver, resolves AWS names and private hosted zones. VPC DNS resolution and DNS hostnames settings affect name resolution and public DNS names.

- A **private hosted zone** provides DNS records visible to associated VPCs.
- Route 53 Resolver inbound endpoints allow on-premises clients to query selected AWS DNS zones.
- Resolver outbound endpoints forward selected queries from VPCs to on-premises DNS servers.
- Resolver rules define forwarding behaviour and can be shared through AWS RAM.
- Route 53 Resolver DNS Firewall filters DNS queries by domain lists.

Avoid hardcoded IPs. Troubleshoot DNS separately from routing: confirm the name resolves to the intended address before testing packet delivery.

## 13. VPC endpoints and AWS PrivateLink

VPC endpoints let workloads reach supported services without using an IGW, public IP, VPN, or NAT gateway.

**Gateway endpoints** support Amazon S3 and DynamoDB. They add service prefix-list routes to selected route tables and can use endpoint policies. They have no endpoint ENI or security group.

**Interface endpoints** use AWS PrivateLink. They create ENIs with private IPs in selected subnets, use security groups, and generally incur hourly and data-processing charges. Enable private DNS when supported so normal regional service names resolve to endpoint IPs. Endpoint policy, resource policy, IAM policy, DNS, route path, and SG must all allow the request.

PrivateLink provides one-way service exposure without full network-level connectivity. Endpoint services can publish applications behind Network Load Balancers to consumer VPCs, including across accounts.

## 14. Load balancing and ingress

- **Application Load Balancer (ALB):** Layer 7 HTTP/HTTPS, host/path/header routing, WebSocket support, and integration with WAF.
- **Network Load Balancer (NLB):** Layer 4 TCP/UDP/TLS, high performance, static IP options, and source-IP preservation depending on configuration.
- **Gateway Load Balancer (GWLB):** inserts scalable third-party virtual network appliances using GENEVE.

Load balancers use subnets and security controls, route only to healthy targets, and do not repair unhealthy applications. Internet-facing load balancers use public subnets; their targets can remain private. Internal load balancers expose private addresses.

## 15. VPC peering

VPC peering provides private routing between two VPCs. The VPCs may be in different accounts and, where supported, different Regions. Add routes on both sides and configure security controls and DNS as required.

Peering is **non-transitive**: if A peers with B and B peers with C, A cannot automatically reach C through B. Overlapping CIDRs are not supported. Peering works well for a small number of direct relationships; a full mesh becomes difficult to manage as VPC count grows.

## 16. Transit Gateway and Cloud WAN

AWS Transit Gateway (TGW) is a Regional hub that connects VPCs, VPNs, and supported Direct Connect paths. Attachments associate with one TGW route table and can propagate routes to one or more tables. Multiple route tables create segmentation, such as production, development, and inspection domains.

VPC subnet route tables must point relevant destinations to the TGW, and TGW route tables must point back to the correct attachment. Connectivity therefore depends on routing at both layers.

Use TGW when centralized routing, many VPCs, or hybrid networks justify the cost and operational model. AWS Cloud WAN adds policy-driven global networking across Regions and sites.

## 17. Hybrid connectivity

**AWS Site-to-Site VPN** establishes encrypted IPsec tunnels between a customer gateway and AWS virtual private gateway or Transit Gateway. AWS supplies two tunnels for redundancy. Dynamic routing uses BGP; static routing is also supported in appropriate configurations.

**AWS Direct Connect (DX)** provides dedicated network connectivity to AWS. It can offer more consistent performance than internet-based paths, but it is not encrypted by default. Use MACsec where supported or VPN over DX when encryption is required. Resilient designs use connections in separate locations/devices and may retain VPN backup.

**AWS Client VPN** provides managed remote-user VPN access. **VPC Lattice** provides application-layer service-to-service connectivity and policy across VPCs without managing full network connectivity.

## 18. Network monitoring and analysis

- **VPC Flow Logs:** capture metadata about accepted/rejected IP traffic for VPCs, subnets, or ENIs. They do not capture full packet payloads and are not real-time packet traces.
- **Reachability Analyzer:** analyses network configuration to determine whether a path between source and destination is reachable and identifies a blocking component. It does not send packets.
- **Network Access Analyzer:** finds unintended network access based on defined requirements.
- **Traffic Mirroring:** copies supported ENI traffic to analysis appliances for deeper inspection.
- **CloudWatch:** provides service metrics and alarms, including NAT gateway and VPN metrics.
- **CloudTrail:** records network-resource API changes.

Log fields, destinations, retention, encryption, and query cost should be planned. Flow Logs help identify rejected traffic, but application logs are still needed for Layer 7 failures.

## 19. Network Firewall and centralized inspection

AWS Network Firewall provides managed stateful inspection for VPC traffic. Route tables steer traffic through firewall endpoints. For high availability, place endpoints in required AZs and preserve symmetric routing so both directions traverse compatible stateful inspection paths.

Centralized inspection through a Transit Gateway and inspection VPC can simplify governance, but it adds routing complexity, data-processing cost, and potential cross-AZ charges. Validate every forward and return route.

## 20. Availability and cost design

Networking resources have both resilience and cost implications:

- Use multiple AZs for load balancers, applications, NAT, endpoints, and firewall paths.
- Keep traffic AZ-local where possible.
- Understand public IPv4, NAT, PrivateLink, TGW, firewall, VPN, DX, Flow Log, and data-transfer pricing.
- Use gateway endpoints for S3/DynamoDB when they fit.
- Avoid unnecessary internet egress and cross-AZ traffic.
- Track network resources and owners with tags.
- Set budgets and cost-allocation reports before large data movement.

Cheapest is not always reliable; most resilient is not always affordable. Document the business trade-off.

## 21. Packet-path troubleshooting

For a failed connection, trace the packet from source to destination and back:

1. Confirm account, Region, VPC, subnet, source and destination IPs.
2. Resolve DNS and verify the returned address family and IP.
3. Confirm the application is listening on the expected protocol, port, and interface.
4. Check source security-group egress and destination SG ingress.
5. Check outbound and inbound NACL rules, including ephemeral return ports.
6. Select the longest-prefix route in the source subnet route table.
7. Inspect the gateway/attachment: IGW, NAT, endpoint, peering, TGW, VPN, DX, or firewall.
8. Verify every intermediate and return route; peering and TGW need routes on both sides/layers.
9. Check load-balancer listeners, target group, health checks, and backend SG.
10. Use Reachability Analyzer, Flow Logs, CloudWatch metrics, and CloudTrail changes.
11. Test with `dig`, `curl -v`, `nc`, `tracepath`, or application-specific tools from the correct source.

Do not open all ports as a diagnostic fix. Make one controlled change, retest, and revert if it does not address the cause.

## 22. Safe read-only lab

Use a temporary learner identity and explicit Region:

```bash
aws sts get-caller-identity
aws configure list
aws ec2 describe-vpcs --query 'Vpcs[].{Vpc:VpcId,CIDR:CidrBlock}' --output table
aws ec2 describe-subnets --query 'Subnets[].{Subnet:SubnetId,Vpc:VpcId,AZ:AvailabilityZone,CIDR:CidrBlock}' --output table
aws ec2 describe-route-tables --query 'RouteTables[].{RouteTable:RouteTableId,Vpc:VpcId}' --output table
aws ec2 describe-security-groups --query 'SecurityGroups[].{Name:GroupName,ID:GroupId,Vpc:VpcId}' --output table
aws ec2 describe-network-acls --query 'NetworkAcls[].{ACL:NetworkAclId,Vpc:VpcId,Default:IsDefault}' --output table
aws ec2 describe-vpc-endpoints --query 'VpcEndpoints[].{ID:VpcEndpointId,Type:VpcEndpointType,Service:ServiceName}' --output table
aws ec2 describe-flow-logs
```

Inventory commands may still be denied by lab policy. If the identity or Region is unexpected, stop before any change.

## 23. Interview quick review

Be ready to compare:

- VPC versus subnet; Region versus AZ.
- Public, private, and isolated subnet.
- Route table, security group, and NACL.
- IGW, NAT gateway, and egress-only IGW.
- Gateway endpoint versus interface endpoint.
- ALB, NLB, and GWLB.
- Peering versus Transit Gateway versus PrivateLink.
- Site-to-Site VPN versus Direct Connect.
- Flow Logs versus Reachability Analyzer versus Traffic Mirroring.

Strong answers trace both forward and return paths, state the trust boundary, include availability and cost, and explain how the design will be monitored.

## Official references

- [VPC basics](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-subnet-basics.html)
- [Subnet route tables](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-route-tables.html)
- [Security groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)
- [Network ACLs](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html)
- [NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)
- [Gateway endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html)
- [Interface endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/interface-endpoints.html)
- [AWS Transit Gateway](https://docs.aws.amazon.com/vpc/latest/tgw/what-is-transit-gateway.html)
