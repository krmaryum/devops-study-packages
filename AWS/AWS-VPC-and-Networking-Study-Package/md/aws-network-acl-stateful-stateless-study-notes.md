# AWS Network ACL Study Notes

## Topic

```text
Network ACL
Network Access Control List
```

Simple meaning:

```text
Network ACL = Subnet-level firewall
```

In AWS VPC, a **Network ACL** controls traffic entering and leaving a subnet.

---

# 1. What Is a Network ACL?

A **Network ACL**, also called **NACL**, is a firewall at the subnet level.

It controls:

```text
Inbound traffic
Outbound traffic
```

Simple line:

```text
NACL decides which traffic is allowed or denied at the subnet boundary.
```

Example:

```text
Internet User
     ↓
Public Subnet
     ↓
EC2 Instance
```

Before traffic reaches the EC2 instance, it passes through the subnet boundary where the Network ACL is checked.

---

# 2. Where Does Network ACL Apply?

Network ACL applies at the **subnet level**.

```text
VPC
 └── Public Subnet
      ├── Network ACL applies here
      └── EC2 Instance
           └── Security Group applies here
```

Important difference:

```text
Network ACL = Subnet level
Security Group = Instance level
```

---

# 3. Network ACL Full Form

```text
NACL = Network Access Control List
```

It is a list of rules that control network access.

---

# 4. Inbound and Outbound Rules

A Network ACL has two types of rules:

```text
Inbound rules
Outbound rules
```

## Inbound Rules

Inbound rules control traffic coming **into** the subnet.

Example:

```text
User from internet → Subnet
```

## Outbound Rules

Outbound rules control traffic going **out of** the subnet.

Example:

```text
Subnet → Internet
```

---

# 5. Network ACL Supports Allow and Deny

Network ACL can have both:

```text
Allow rules
Deny rules
```

Example:

```text
Allow HTTP 80 from everyone
Deny HTTP 80 from one specific IP
```

This is different from Security Groups because Security Groups only support allow rules.

---

# 6. Rule Number Concept

Network ACL rules are evaluated by rule number.

Important memory line:

```text
Lower number = Higher priority
```

Example:

```text
Rule 90  DENY   TCP 80 from your IP
Rule 100 ALLOW  TCP 80 from everyone
```

Result:

```text
Traffic is denied
```

Why?

```text
Rule 90 is checked before Rule 100.
```

---

# 7. First Matching Rule Wins

Network ACL stops at the first matching rule.

```text
First matching rule wins
```

Example:

```text
Rule 90  DENY   TCP 80 from 1.2.3.4/32
Rule 100 ALLOW  TCP 80 from 0.0.0.0/0
```

If traffic comes from:

```text
1.2.3.4/32
```

Then rule 90 matches first, so the traffic is denied.

AWS will not continue checking rule 100.

---

# 8. Default Network ACL

A default Network ACL usually allows all inbound and outbound traffic.

Simple idea:

```text
Default NACL = Allows all traffic by default
```

This is useful for starting labs, but in production, custom NACLs can be used for more control.

---

# 9. Custom Network ACL

A custom Network ACL is more restrictive.

Simple idea:

```text
Custom NACL = You define the allow and deny rules
```

When creating custom NACL rules, you must be careful because NACL is stateless.

That means return traffic also needs rules.

---

# 10. Stateful and Stateless Explanation

This is very important for AWS interviews and labs.

---

## Stateful Meaning

```text
Stateful = Remembers the connection
```

If a firewall is stateful, it remembers that a request was allowed.

Then it automatically allows the response traffic back.

Simple example:

```text
Request goes out
Response comes back automatically
```

Example flow:

```text
EC2 Instance → Website Request
Website → EC2 Response
```

If the firewall is stateful, you do not need to create a separate return rule for the response.

---

## Stateless Meaning

```text
Stateless = Does not remember the connection
```

If a firewall is stateless, it checks inbound and outbound traffic separately.

It does not remember that a request was allowed.

So you must allow both:

```text
Request traffic
Response traffic
```

Simple example:

```text
Request goes out = Needs outbound rule
Response comes back = Needs inbound rule
```

---

# 11. Security Group Is Stateful

A Security Group is stateful.

```text
Security Group = Stateful
```

Meaning:

```text
If inbound request is allowed, return outbound response is automatically allowed.
If outbound request is allowed, return inbound response is automatically allowed.
```

Example:

```text
User → EC2 on port 80
```

If Security Group allows inbound HTTP 80, the EC2 response is automatically allowed back.

You do not need a separate outbound return rule for that same connection.

---

# 12. Network ACL Is Stateless

A Network ACL is stateless.

```text
Network ACL = Stateless
```

Meaning:

```text
Inbound traffic is checked separately.
Outbound traffic is checked separately.
```

If you allow inbound HTTP traffic but forget outbound return traffic, the connection may fail.

Example:

```text
User → Public Subnet EC2 on TCP 80
EC2 → User response on ephemeral port
```

For NACL, you may need:

```text
Inbound: Allow TCP 80
Outbound: Allow ephemeral ports
```

---

# 13. What Are Ephemeral Ports?

Ephemeral ports are temporary high-numbered ports used for return traffic.

Simple meaning:

```text
Ephemeral port = Temporary return port
```

For example:

```text
User browser uses a temporary port like 49152
Web server receives request on port 80
Web server sends response back to user's temporary port
```

That is why NACL rules often need ephemeral port ranges for return traffic.

Common ephemeral port range:

```text
1024-65535
```

Note:

```text
The exact range can depend on the operating system.
```

For AWS labs, it is common to allow:

```text
TCP 1024-65535
```

for return traffic when testing.

---

# 14. Security Group vs Network ACL

| Feature | Security Group | Network ACL |
|---|---|---|
| Level | Instance level | Subnet level |
| Type | Stateful | Stateless |
| Rules supported | Allow only | Allow and Deny |
| Return traffic | Automatically allowed | Must be explicitly allowed |
| Rule order | No rule-number order | Evaluated by rule number |
| Applies to | ENI/EC2 instance | Entire subnet |
| Best use | Instance protection | Subnet boundary protection |

---

# 15. Easy Analogy

Think of an office building.

```text
Network ACL = Main gate security
Security Group = Room door security
```

Flow:

```text
Visitor
  ↓
Main Gate Security = NACL
  ↓
Room Door Security = Security Group
  ↓
Person/Office = EC2 Instance
```

Meaning:

```text
Traffic must pass subnet-level security first.
Then it must pass instance-level security.
```

---

# 16. Example: Allow Website Traffic

Suppose you have a public EC2 web server running on HTTP port 80.

## Security Group Rule

Inbound:

```text
Allow TCP 80 from 0.0.0.0/0
```

Because Security Group is stateful, return traffic is automatically allowed.

## Network ACL Rules

Inbound:

```text
Allow TCP 80 from 0.0.0.0/0
```

Outbound:

```text
Allow TCP 1024-65535 to 0.0.0.0/0
```

Why outbound ephemeral ports?

```text
Because NACL is stateless and return traffic must be allowed separately.
```

---

# 17. Example: Temporary Deny Rule

In an AWS lab, you may create a temporary deny rule to test NACL behavior.

Example:

```text
Rule 90  DENY   TCP 80 from your public IP /32
Rule 100 ALLOW  TCP 80 from 0.0.0.0/0
```

Expected result:

```text
Your browser cannot access the website.
```

Why?

```text
Rule 90 has a lower number, so it is checked first.
The deny rule matches your IP.
Traffic is blocked before the allow rule is checked.
```

After removing the deny rule:

```text
Website works again.
```

---

# 18. Common Ports

| Service | Protocol | Port |
|---|---|---|
| SSH | TCP | 22 |
| HTTP | TCP | 80 |
| HTTPS | TCP | 443 |
| MySQL | TCP | 3306 |
| PostgreSQL | TCP | 5432 |
| RDP | TCP | 3389 |

---

# 19. Common NACL Troubleshooting

## Problem 1: Website Not Opening

Possible reasons:

```text
Inbound TCP 80 is not allowed
Outbound ephemeral ports are not allowed
Deny rule is matched first
Wrong subnet is associated with the NACL
Security Group also blocks traffic
```

---

## Problem 2: SSH Not Working

Check:

```text
Inbound TCP 22 from your IP
Outbound ephemeral ports
Correct NACL association
Security Group inbound SSH rule
EC2 instance has public IP or correct private access path
```

---

## Problem 3: Rule Looks Correct But Traffic Still Fails

Check rule order:

```text
Lower-numbered deny rule may be matching first.
```

Example:

```text
Rule 90  DENY
Rule 100 ALLOW
```

Result:

```text
Deny wins if rule 90 matches first.
```

---

# 20. Best Practices

```text
Use Security Groups for most instance-level control.
Use Network ACLs for subnet-level guardrails.
Keep rule numbers planned and organized.
Use lower numbers for high-priority rules.
Be careful with deny rules.
Allow return traffic because NACLs are stateless.
Avoid opening unnecessary ports.
Restrict SSH/RDP to trusted IPs only.
Document every rule clearly.
Remove temporary deny rules after testing.
```

---

# 21. Interview Questions and Short Answers

## Q1. What is a Network ACL?

```text
A Network ACL is a subnet-level firewall in AWS VPC.
```

## Q2. Is Network ACL stateful or stateless?

```text
Network ACL is stateless.
```

## Q3. Is Security Group stateful or stateless?

```text
Security Group is stateful.
```

## Q4. Can Network ACL have deny rules?

```text
Yes, Network ACL supports both allow and deny rules.
```

## Q5. Can Security Group have deny rules?

```text
No, Security Group supports allow rules only.
```

## Q6. What does lower rule number mean in NACL?

```text
Lower rule number means higher priority.
```

## Q7. What does first matching rule wins mean?

```text
When a NACL rule matches traffic, AWS applies that rule and stops checking further rules.
```

## Q8. Why do NACLs need ephemeral port rules?

```text
Because NACLs are stateless and return traffic must be allowed separately.
```

---

# 22. Memory Lines

```text
NACL protects subnet.
Security Group protects instance.
```

```text
NACL is stateless.
Security Group is stateful.
```

```text
NACL supports allow and deny.
Security Group supports allow only.
```

```text
Lower rule number has higher priority.
```

```text
First matching NACL rule wins.
```

---

# 23. Final Summary

A Network ACL is a subnet-level firewall in AWS VPC.

It controls inbound and outbound traffic using numbered rules.

The most important concept is:

```text
NACL is stateless.
```

This means inbound and outbound traffic are checked separately.

Security Group is different:

```text
Security Group is stateful.
```

This means return traffic is automatically allowed for an allowed connection.

Final one-line summary:

```text
Network ACL controls subnet traffic with ordered allow/deny rules, while Security Group protects instances with stateful allow rules.
```
