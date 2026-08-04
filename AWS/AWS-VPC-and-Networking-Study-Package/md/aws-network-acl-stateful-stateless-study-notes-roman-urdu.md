# AWS Network ACL Study Notes — Roman Urdu

## Topic

```text
Network ACL
Network Access Control List
```

Simple meaning:

```text
Network ACL = Subnet-level firewall
```

AWS VPC mein **Network ACL** subnet ke andar aane aur subnet se bahar jane wali traffic ko control karta hai.

---

# 1. Network ACL Kya Hai?

**Network ACL**, jise **NACL** bhi kehte hain, subnet level par firewall hota hai.

Ye control karta hai:

```text
Inbound traffic
Outbound traffic
```

Simple line:

```text
NACL subnet boundary par decide karta hai ke traffic allow hogi ya deny.
```

Example:

```text
Internet User
     ↓
Public Subnet
     ↓
EC2 Instance
```

EC2 instance tak pohanchne se pehle traffic subnet boundary se guzarti hai, jahan Network ACL check hota hai.

---

# 2. Network ACL Kahan Apply Hota Hai?

Network ACL **subnet level** par apply hota hai.

```text
VPC
 └── Public Subnet
      ├── Network ACL yahan apply hota hai
      └── EC2 Instance
           └── Security Group yahan apply hota hai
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

Ye rules ki list hoti hai jo network access ko control karti hai.

---

# 4. Inbound aur Outbound Rules

Network ACL mein do types ke rules hote hain:

```text
Inbound rules
Outbound rules
```

## Inbound Rules

Inbound rules traffic ko control karte hain jo subnet ke **andar** aa rahi hoti hai.

Example:

```text
Internet user → Subnet
```

## Outbound Rules

Outbound rules traffic ko control karte hain jo subnet se **bahar** ja rahi hoti hai.

Example:

```text
Subnet → Internet
```

---

# 5. Network ACL Allow aur Deny Dono Support Karta Hai

Network ACL mein dono types ke rules ho sakte hain:

```text
Allow rules
Deny rules
```

Example:

```text
HTTP 80 sab ke liye allow
HTTP 80 kisi specific IP ke liye deny
```

Ye Security Group se different hai, kyun ke Security Group sirf allow rules support karta hai.

---

# 6. Rule Number Concept

Network ACL rules rule number ke hisaab se evaluate hote hain.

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
Traffic deny ho jayegi
```

Why?

```text
Rule 90, Rule 100 se pehle check hota hai.
```

---

# 7. First Matching Rule Wins

Network ACL pehli matching rule par ruk jata hai.

```text
First matching rule wins
```

Example:

```text
Rule 90  DENY   TCP 80 from 1.2.3.4/32
Rule 100 ALLOW  TCP 80 from 0.0.0.0/0
```

Agar traffic is IP se aati hai:

```text
1.2.3.4/32
```

To rule 90 pehle match ho jayegi, is liye traffic deny ho jayegi.

AWS phir rule 100 check nahi karega.

---

# 8. Default Network ACL

Default Network ACL usually all inbound aur outbound traffic allow karta hai.

Simple idea:

```text
Default NACL = By default all traffic allow karta hai
```

Labs start karne ke liye ye useful hota hai, lekin production mein zyada control ke liye custom NACL use kiya ja sakta hai.

---

# 9. Custom Network ACL

Custom Network ACL zyada restrictive hota hai.

Simple idea:

```text
Custom NACL = Rules aap khud define karte hain
```

Custom NACL rules banate waqt careful rehna zaroori hai, kyun ke NACL stateless hota hai.

Iska matlab hai return traffic ke liye bhi rules chahiye hote hain.

---

# 10. Stateful aur Stateless Explanation

Ye AWS interviews aur labs ke liye bohat important concept hai.

---

## Stateful Meaning

```text
Stateful = Connection ko yaad rakhta hai
```

Agar firewall stateful hai, to wo yaad rakhta hai ke request allow hui thi.

Phir response traffic ko automatically wapas allow kar deta hai.

Simple example:

```text
Request bahar jati hai
Response automatically wapas aa jata hai
```

Example flow:

```text
EC2 Instance → Website Request
Website → EC2 Response
```

Agar firewall stateful hai, to response ke liye separate return rule banane ki zaroorat nahi hoti.

---

## Stateless Meaning

```text
Stateless = Connection ko yaad nahi rakhta
```

Agar firewall stateless hai, to wo inbound aur outbound traffic ko separately check karta hai.

Wo ye yaad nahi rakhta ke request pehle allow hui thi.

Is liye aapko dono allow karne hote hain:

```text
Request traffic
Response traffic
```

Simple example:

```text
Request bahar jati hai = Outbound rule chahiye
Response wapas aata hai = Inbound rule chahiye
```

---

# 11. Security Group Stateful Hota Hai

Security Group stateful hota hai.

```text
Security Group = Stateful
```

Meaning:

```text
Agar inbound request allow hai, to return outbound response automatically allow hota hai.
Agar outbound request allow hai, to return inbound response automatically allow hota hai.
```

Example:

```text
User → EC2 on port 80
```

Agar Security Group inbound HTTP 80 allow karta hai, to EC2 ka response automatically wapas allow ho jata hai.

Usi connection ke liye separate outbound return rule ki zaroorat nahi hoti.

---

# 12. Network ACL Stateless Hota Hai

Network ACL stateless hota hai.

```text
Network ACL = Stateless
```

Meaning:

```text
Inbound traffic separately check hoti hai.
Outbound traffic separately check hoti hai.
```

Agar aap inbound HTTP traffic allow kar dein lekin outbound return traffic allow na karein, to connection fail ho sakta hai.

Example:

```text
User → Public Subnet EC2 on TCP 80
EC2 → User response on ephemeral port
```

NACL ke liye aapko ye rules chahiye ho sakte hain:

```text
Inbound: Allow TCP 80
Outbound: Allow ephemeral ports
```

---

# 13. Ephemeral Ports Kya Hote Hain?

Ephemeral ports temporary high-numbered ports hote hain jo return traffic ke liye use hote hain.

Simple meaning:

```text
Ephemeral port = Temporary return port
```

Example:

```text
User browser temporary port 49152 use karta hai
Web server request port 80 par receive karta hai
Web server response user ke temporary port par wapas bhejta hai
```

Isi liye NACL rules mein aksar return traffic ke liye ephemeral port ranges allow karne hote hain.

Common ephemeral port range:

```text
1024-65535
```

Note:

```text
Exact range operating system ke hisaab se different ho sakti hai.
```

AWS labs mein testing ke liye commonly allow kiya jata hai:

```text
TCP 1024-65535
```

---

# 14. Security Group vs Network ACL

| Feature | Security Group | Network ACL |
|---|---|---|
| Level | Instance level | Subnet level |
| Type | Stateful | Stateless |
| Rules supported | Allow only | Allow and Deny |
| Return traffic | Automatically allowed | Explicitly allow karni hoti hai |
| Rule order | Rule-number order nahi hota | Rule number ke hisaab se evaluate hota hai |
| Applies to | ENI/EC2 instance | Entire subnet |
| Best use | Instance protection | Subnet boundary protection |

---

# 15. Easy Analogy

Ek office building ka example sochen.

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
Traffic pehle subnet-level security se guzarti hai.
Phir instance-level security se guzarti hai.
```

---

# 16. Example: Website Traffic Allow Karna

Suppose aapke paas public EC2 web server hai jo HTTP port 80 par run kar raha hai.

## Security Group Rule

Inbound:

```text
Allow TCP 80 from 0.0.0.0/0
```

Because Security Group stateful hai, return traffic automatically allow ho jati hai.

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
Because NACL stateless hai aur return traffic separately allow karni hoti hai.
```

---

# 17. Example: Temporary Deny Rule

AWS lab mein NACL behavior test karne ke liye temporary deny rule create ki ja sakti hai.

Example:

```text
Rule 90  DENY   TCP 80 from your public IP /32
Rule 100 ALLOW  TCP 80 from 0.0.0.0/0
```

Expected result:

```text
Aapka browser website access nahi kar sakega.
```

Why?

```text
Rule 90 ka number lower hai, is liye wo pehle check hoti hai.
Deny rule aapki IP se match hoti hai.
Traffic allow rule se pehle hi block ho jati hai.
```

Deny rule remove karne ke baad:

```text
Website dobara work karegi.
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

## Problem 1: Website Open Nahi Ho Rahi

Possible reasons:

```text
Inbound TCP 80 allow nahi hai
Outbound ephemeral ports allow nahi hain
Deny rule pehle match ho rahi hai
Wrong subnet NACL ke sath associated hai
Security Group bhi traffic block kar raha hai
```

---

## Problem 2: SSH Work Nahi Kar Raha

Check:

```text
Inbound TCP 22 from your IP
Outbound ephemeral ports
Correct NACL association
Security Group inbound SSH rule
EC2 instance ke paas public IP hai ya correct private access path hai
```

---

## Problem 3: Rule Correct Lag Rahi Hai Lekin Traffic Fail Hai

Rule order check karein:

```text
Lower-numbered deny rule pehle match ho sakti hai.
```

Example:

```text
Rule 90  DENY
Rule 100 ALLOW
```

Result:

```text
Agar rule 90 match hoti hai to deny wins.
```

---

# 20. Best Practices

```text
Most instance-level control ke liye Security Groups use karein.
Subnet-level guardrails ke liye Network ACLs use karein.
Rule numbers planned aur organized rakhein.
High-priority rules ke liye lower numbers use karein.
Deny rules ke sath careful rahen.
Return traffic allow karein because NACLs stateless hote hain.
Unnecessary ports open na karein.
SSH/RDP ko sirf trusted IPs tak restrict karein.
Har rule ko clearly document karein.
Testing ke baad temporary deny rules remove kar dein.
```

---

# 21. Interview Questions and Short Answers

## Q1. Network ACL kya hai?

```text
Network ACL AWS VPC mein subnet-level firewall hota hai.
```

## Q2. Network ACL stateful hai ya stateless?

```text
Network ACL stateless hota hai.
```

## Q3. Security Group stateful hai ya stateless?

```text
Security Group stateful hota hai.
```

## Q4. Kya Network ACL deny rules support karta hai?

```text
Haan, Network ACL allow aur deny dono rules support karta hai.
```

## Q5. Kya Security Group deny rules support karta hai?

```text
Nahi, Security Group sirf allow rules support karta hai.
```

## Q6. NACL mein lower rule number ka kya matlab hai?

```text
Lower rule number ka matlab higher priority hota hai.
```

## Q7. First matching rule wins ka kya matlab hai?

```text
Jab NACL rule traffic se match ho jati hai, AWS us rule ko apply karta hai aur further rules check nahi karta.
```

## Q8. NACLs ko ephemeral port rules kyun chahiye hote hain?

```text
Because NACLs stateless hote hain aur return traffic separately allow karni hoti hai.
```

---

# 22. Memory Lines

```text
NACL subnet ko protect karta hai.
Security Group instance ko protect karta hai.
```

```text
NACL stateless hota hai.
Security Group stateful hota hai.
```

```text
NACL allow aur deny dono support karta hai.
Security Group sirf allow support karta hai.
```

```text
Lower rule number ki priority zyada hoti hai.
```

```text
First matching NACL rule wins.
```

---

# 23. Final Summary

Network ACL AWS VPC mein subnet-level firewall hota hai.

Ye numbered rules ke through inbound aur outbound traffic control karta hai.

Sab se important concept:

```text
NACL stateless hota hai.
```

Iska matlab inbound aur outbound traffic separately check hoti hai.

Security Group different hota hai:

```text
Security Group stateful hota hai.
```

Iska matlab allowed connection ke liye return traffic automatically allow hoti hai.

Final one-line summary:

```text
Network ACL ordered allow/deny rules se subnet traffic control karta hai, jab ke Security Group stateful allow rules se instances ko protect karta hai.
```
