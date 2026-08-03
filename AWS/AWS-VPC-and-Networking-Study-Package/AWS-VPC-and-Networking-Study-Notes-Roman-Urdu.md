# AWS VPC and Networking — Roman Urdu Study Notes

## 1. Amazon VPC kya hai?

Amazon VPC AWS ke andar logically isolated virtual network hai. Aap IP ranges, subnets, route tables, gateways aur security controls design karte hain. **VPC ek Region ki tamam Availability Zones mein span karta hai**, lekin har subnet sirf **ek AZ** ke andar hota hai.

Network design service names se nahi, traffic flows se shuru karein: connection kaun initiate karega, destination kya hai, protocol/port kya hai, DNS name kya hai, trust boundary kahan hai aur kitni availability chahiye.

[More information Click here](./md/Amazon-VPC-and-Traffic-Flow-Design-Study-Notes-Roman-Urdu.md)

## 2. CIDR aur IP planning

CIDR address range aur prefix length show karta hai. Chhota prefix number bari network ko represent karta hai. `10.0.0.0/16`, `10.0.1.0/24` se bara network hai.

- VPC, on-premises, partner aur future networks ke CIDRs overlap na hon.
- Environment, Region, AZ aur tier ke liye address space reserve karein.
- Scaling aur managed services ke liye extra range chhorein.
- Central allocation ke liye VPC IPAM use kiya ja sakta hai.
- AWS har IPv4 subnet ke pehle chaar aur aakhri address reserve karta hai.

VPC IPv4-only ya dual stack ho sakta hai. IPv6 globally unique hota hai aur IGW par NAT nahi hota, magar routing aur security rules phir bhi lazmi hain.

## 3. Public, private aur isolated subnet

**Public subnet** ke route table mein internet gateway ka route hota hai. Sirf route se instance public nahi hota; public IP/IPv6, allowed SG/NACL aur listening service bhi chahiye.

**Private subnet** mein direct IGW route nahi hota. IPv4 workload outbound internet ke liye NAT gateway use kar sakta hai. **Isolated subnet** ka internet route nahi hota aur database jaise restricted tier ke liye use hota hai.

Production mein kam az kam do AZs use karein. Har AZ mein equivalent public, app aur data subnet banayein.

## 4. Route tables

Har subnet ek route table ke sath associated hota hai. Ek route table multiple subnets ke sath attach ho sakta hai. Har route mein **destination** aur **target** hota hai.

Common targets: `local`, IGW, NAT gateway, VPC peering, Transit Gateway, virtual private gateway, network interface aur VPC endpoint.

AWS **most-specific route**, yani longest-prefix match select karta hai. `10.20.0.0/16` route, `0.0.0.0/0` se zyada specific hai. IPv4 aur IPv6 routes alag hain: `0.0.0.0/0` IPv6 ko cover nahi karta; IPv6 default `::/0` hai.

Main route table ko simple rakhein aur purpose-specific custom tables explicitly subnets ke sath associate karein.

## 5. Internet Gateway

IGW VPC aur internet ke darmiyan connectivity deta hai. Public subnet mein aam tor par `0.0.0.0/0 → IGW` aur dual-stack ke liye `::/0 → IGW` route hota hai.

Direct inbound IPv4 ke liye:

1. IGW route.
2. Public IPv4 ya Elastic IP.
3. SG inbound permission.
4. NACL inbound aur return permission.
5. Correct port par listening application.
6. Sahi return path.

## 6. NAT Gateway

Public NAT gateway private-subnet resources ko outbound IPv4 internet connection start karne deta hai, lekin internet se unsolicited inbound connection accept nahi karta. NAT public subnet mein banta hai, Elastic IP use karta hai aur us subnet ka route IGW ki taraf hota hai. Private subnet ka `0.0.0.0/0` route NAT ki taraf hota hai.

Production mein har AZ ka apna NAT banayein aur private subnet ko same-AZ NAT par route karein. Single NAT failure aur cross-AZ cost ka risk ban sakta hai. NAT hourly aur data-processing charges rakhta hai. S3/DynamoDB gateway endpoint aur dusri services ke interface endpoints NAT traffic kam kar sakte hain.

Private NAT gateway private networks ke darmiyan address translation karta hai; IGW ke through internet access nahi deta.

## 7. IPv6 egress

IPv6 ko internet routing ke liye NAT ki zaroorat nahi. Outbound-only IPv6 ke liye **egress-only internet gateway** use hota hai. `::/0` route us ki taraf point karta hai. Dual-stack workload par IPv4 aur IPv6 dono ke routes aur security rules separately test karein.

## 8. Security Groups

Security group resource/ENI-level **stateful, allow-only** firewall hai. Rule mein protocol, port aur source/destination hota hai. Deny rule nahi hota.

Stateful ka matlab allowed connection ka response automatically allow hota hai. Tier-to-tier design mein SG references use karein: app SG TCP 8080 sirf ALB SG se allow kare; DB SG TCP 5432 sirf app SG se allow kare.

- SSH/RDP ko `0.0.0.0/0` ya `::/0` se allow na karein.
- Har tier ka separate SG rakhein.
- Broad ports aur unused rules remove karein.
- Outbound rules ko bhi least privilege ka hissa samjhein.
- SG reference doosre SG ke rules copy nahi karta; us SG se associated interfaces ko source banata hai.

## 9. Network ACL

NACL subnet-level **stateless** filter hai. Is mein numbered inbound/outbound allow aur deny rules hote hain. Lowest number pehle evaluate hota hai aur first match apply hota hai.

Stateless hone ki wajah se return traffic, khas tor par ephemeral ports, explicitly allow karne padte hain. Default NACL traffic allow karta hai. Naya custom NACL rules add hone tak sab deny karta hai. NACL coarse subnet guardrail hai; SG main workload control hai.

## 10. SG versus NACL

| Feature | Security Group | NACL |
|---|---|---|
| Level | ENI/resource | Subnet |
| State | Stateful | Stateless |
| Rules | Allow only | Allow aur deny |
| Evaluation | Tamam rules | Number order, first match |
| Return traffic | Automatically | Explicit rule required |

Packet ko dono controls pass karne hote hain.

## 11. ENI aur IP addresses

ENI virtual network card hai. Is ke paas primary private IP, optional secondary IPs, security groups aur MAC address ho sakta hai. Load balancers aur interface endpoints bhi customer subnets mein ENIs create kar sakte hain.

Private IPv4 connected network ke andar use hota hai. Auto-assigned public IPv4 stop/start par change ho sakta hai. Elastic IP static public address hai jo release hone tak rehta hai aur cost ho sakti hai. DNS ko changing addresses abstract karne ke liye use karein.

## 12. VPC DNS

AmazonProvidedDNS/Route 53 Resolver AWS names aur private hosted zones resolve karta hai.

- Private hosted zone associated VPCs ke liye private DNS records deti hai.
- Inbound Resolver endpoint on-premises clients ko AWS private DNS query karne deta hai.
- Outbound endpoint selected queries on-premises DNS ko forward karta hai.
- Resolver rules forwarding control karti hain.
- DNS Firewall domain lists ke zariye queries filter karta hai.

Network troubleshoot karte waqt pehle dekhein DNS sahi IP aur address family return kar raha hai ya nahi.

## 13. VPC endpoints aur PrivateLink

VPC endpoint supported AWS service tak private access deta hai; IGW, public IP ya NAT required nahi hota.

**Gateway endpoint** S3 aur DynamoDB ke liye hota hai. Selected route tables mein AWS prefix-list route add hota hai. Is ka ENI ya SG nahi hota.

**Interface endpoint** PrivateLink use karta hai. Selected subnets mein private-IP ENIs create karta hai, SG use karta hai aur hourly/data charges ho sakte hain. Supported service ke liye private DNS enable karne se normal regional hostname endpoint IP par resolve hota hai.

Endpoint policy, IAM/resource policy, DNS aur SG sab correct hone chahiye. PrivateLink one-way service exposure deta hai; poore networks ko connect nahi karta.

## 14. Load balancers

- **ALB:** Layer 7 HTTP/HTTPS; host/path rules aur WAF integration.
- **NLB:** Layer 4 TCP/UDP/TLS; high performance aur static IP options.
- **GWLB:** virtual network/security appliances ko scalable path mein insert karta hai.

Internet-facing load balancer public subnets mein ho sakta hai jabke targets private subnets mein rehte hain. Health check fail ho to load balancer target ko traffic nahi deta.

## 15. VPC Peering

Peering do VPCs ke darmiyan private routing deta hai. Dono taraf routes aur security controls chahiye. Peering **non-transitive** hai: A-B aur B-C peering se A ko automatically C access nahi milta. Overlapping CIDRs supported nahi. Chhoti direct connections ke liye theek hai, lekin bohat VPCs ka full mesh complex ho jata hai.

## 16. Transit Gateway

Transit Gateway VPCs, VPNs aur supported Direct Connect paths ko hub-and-spoke model mein connect karta hai. Har attachment ek TGW route table ke sath associated hoti hai aur routes multiple tables mein propagate ho sakte hain. Separate route tables production, development aur inspection ko segment kar sakte hain.

VPC subnet route table ko TGW ki taraf route chahiye aur TGW table ko destination attachment ki taraf. Return path bhi correct hona chahiye.

## 17. Hybrid connectivity

**Site-to-Site VPN** internet par encrypted IPsec tunnels deta hai. AWS do tunnels provide karta hai. Dynamic routing BGP use kar sakti hai.

**Direct Connect** dedicated private connectivity deta hai aur zyada consistent performance de sakta hai, lekin default se encrypted nahi. Encryption ke liye supported MACsec ya VPN over DX use karein. Resilience ke liye separate connections/locations aur VPN backup useful hain.

**Client VPN** remote users ke liye managed VPN hai. **VPC Lattice** VPCs ke darmiyan application-layer service connectivity aur policies provide karta hai.

## 18. Monitoring aur analysis

- **VPC Flow Logs:** accepted/rejected IP traffic ka metadata; full packet payload nahi.
- **Reachability Analyzer:** configuration analyse karke batata hai path reachable hai ya kis component ne block kiya; packets send nahi karta.
- **Network Access Analyzer:** unintended access paths find karta hai.
- **Traffic Mirroring:** ENI traffic copy karke deep inspection appliance ko deta hai.
- **CloudWatch:** NAT, VPN aur service metrics/alarms.
- **CloudTrail:** network resource API changes.

Flow Logs Layer 7 application error explain nahi karte; application logs bhi check karein.

## 19. Network Firewall aur inspection

AWS Network Firewall managed stateful inspection deta hai. Route tables traffic ko firewall endpoints se guzarti hain. Stateful inspection ke liye forward aur return traffic ka symmetric path important hai.

Central inspection VPC governance simplify kar sakta hai lekin routing, TGW, data processing aur cross-AZ costs barha sakta hai.

## 20. Availability aur cost

- Load balancer, app, NAT, endpoint aur firewall paths multiple AZs mein design karein.
- Traffic ko same AZ mein rakhna resilience aur cost ke liye useful hai.
- Public IPv4, NAT, PrivateLink, TGW, firewall, VPN, DX, Flow Logs aur data transfer charges samjhein.
- S3/DynamoDB ke liye suitable gateway endpoint use karein.
- Resource ownership tags aur budgets configure karein.

## 21. Packet troubleshooting sequence

1. Account, Region, VPC, subnet, source aur destination IP verify karein.
2. DNS se returned IPv4/IPv6 address check karein.
3. Application correct interface aur port par listen kar rahi hai?
4. Source SG egress aur destination SG ingress check karein.
5. Dono directions ke NACL aur ephemeral ports verify karein.
6. Longest-prefix route select karein.
7. IGW/NAT/endpoint/peering/TGW/VPN/DX/firewall attachment inspect karein.
8. Har intermediate aur return route verify karein.
9. Load balancer listener, target group aur health check dekhein.
10. Reachability Analyzer, Flow Logs, metrics aur recent CloudTrail changes use karein.

Diagnostic ke liye sab ports public na kholein. Ek controlled change karein, retest karein aur result na mile to revert karein.

## 22. Safe read-only lab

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

Unexpected identity ya Region ho to change karne se pehle stop karein.

## Official references

- [VPC basics](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-subnet-basics.html)
- [Subnet route tables](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-route-tables.html)
- [Security groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)
- [Network ACLs](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html)
- [NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)
- [VPC endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-aws-services.html)
- [AWS Transit Gateway](https://docs.aws.amazon.com/vpc/latest/tgw/what-is-transit-gateway.html)
