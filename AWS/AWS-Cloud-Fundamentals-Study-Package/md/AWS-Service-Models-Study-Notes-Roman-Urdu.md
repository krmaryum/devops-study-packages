# AWS Service Models — Roman Urdu Study Notes

## Introduction

Cloud service models yeh batate hain ke IT system ka kaunsa hissa **customer** manage karega aur kaunsa hissa **cloud provider**, yani AWS, manage karega.

Jaisay jaisay hum IaaS se PaaS, SaaS aur Serverless ki taraf jate hain, customer ki infrastructure-manage karne ki zimmedari kam hoti jati hai aur provider ki zimmedari barhti jati hai.

```text
Zyada customer control                              Kam customer control
        IaaS  ──────>  PaaS  ──────>  SaaS / Serverless

Zyada customer management                       Zyada provider management
```

## Asaan misaal — Khana tayyar karna

Service models ko khanay ki misaal se samjhein:

- **On-Premises:** Ghar, kitchen, ingredients aur cooking — sab kuch aap khud manage karte hain.
- **IaaS:** Kitchen rent par mil jati hai, lekin ingredients aur cooking aap khud karte hain.
- **PaaS:** Kitchen aur ingredients tayyar milte hain; aap recipe aur final dish par focus karte hain.
- **SaaS:** Tayyar khana milta hai; aap sirf use karte hain.
- **Serverless:** Aap sirf order ya instructions dete hain; resources zarurat ke mutabiq automatically arrange ho jate hain.

---

## 1. IaaS — Infrastructure as a Service

IaaS mein AWS basic computing infrastructure provide karta hai. Customer ko virtual server par zyada control milta hai, lekin uski management ki zimmedari bhi zyada hoti hai.

### AWS kya manage karta hai?

- Physical data centers
- Physical servers
- Physical networking
- Storage hardware
- Virtualization layer

### Customer kya manage karta hai?

- Guest operating system
- Operating-system updates aur security patches
- Installed packages aur software
- Application aur application configuration
- Application data
- Users aur permissions
- Host firewall
- EC2 security groups aur doosri resource configurations

### AWS example — Amazon EC2

Jab customer EC2 instance launch karta hai, AWS physical server aur virtualization provide karta hai. Lekin instance ke andar Ubuntu, Amazon Linux ya Windows ko configure, secure aur patch karna customer ki zimmedari hoti hai.

```text
AWS      → Data center + hardware + virtualization
Customer → Guest OS + patches + software + application + data
```

### Important point

EC2 ko stop ya start karna aasaan hai, lekin EC2 ka guest operating system automatically customer ki responsibility se bahar nahi hota. Customer ko updates, hardening, malware protection aur application security ka khayal rakhna hota hai.

---

## 2. PaaS — Platform as a Service

PaaS mein provider infrastructure ke saath operating system, runtime aur platform ke bohat se operational tasks bhi manage karta hai. Customer server administration ke bajaye application code aur data par zyada focus karta hai.

### Provider kya manage karta hai?

- Physical infrastructure
- Virtualization
- Operating system
- Runtime environment
- Platform maintenance
- Platform availability aur scaling ke kai tasks

### Customer kya manage karta hai?

- Application code
- Application settings
- Application data
- User access
- Application-level security

### AWS examples

- AWS Elastic Beanstalk
- AWS App Runner

### Amazon RDS ki position

Amazon RDS ko aam tor par **managed database service** ya **DBaaS — Database as a Service** kaha jata hai. Responsibility samajhne ke liye ise PaaS ke qareeb rakha ja sakta hai.

AWS RDS mein aam tor par yeh cheezen manage karta hai:

- Underlying database server
- Operating system
- Database software installation
- Automated backups ki facility
- Maintenance aur patching ke kai tasks
- Hardware replacement

Customer ki zimmedari mein aam tor par yeh cheezen rehti hain:

- Database design aur schema
- Database users aur permissions
- Data
- Queries aur application connections
- Database configuration ke available options
- Backup retention aur maintenance-window settings
- Data encryption aur access decisions

> RDS ek pure general-purpose PaaS ke bajaye managed database service hai. Is liye ise PaaS jaisi responsibility model ki example samajhna zyada theek hai.

---

## 3. SaaS — Software as a Service

SaaS ek ready-to-use software application hoti hai. Customer ko servers, operating system, runtime ya application code manage nahi karna padta.

### Provider kya manage karta hai?

- Infrastructure
- Operating system
- Runtime
- Application code
- Updates aur patches
- Application availability

### Customer kya manage karta hai?

- User accounts
- Access permissions
- Application settings
- Apna data
- Data ka safe aur correct use

### Common examples

- Gmail
- Microsoft 365
- Salesforce
- Zoom

Customer aam tor par web browser ya mobile application ke through SaaS application use karta hai.

```text
Provider → Puri application aur underlying platform manage karta hai
Customer → Application use, users, settings aur apna data manage karta hai
```

---

## 4. Serverless

Serverless model mein customer ko server create, patch ya manually scale nahi karna padta. Customer application code, event, permissions aur configuration par focus karta hai.

### AWS kya manage karta hai?

- Physical aur virtual servers
- Operating system
- Runtime infrastructure
- Resource provisioning
- Automatic scaling
- Underlying infrastructure availability

### Customer kya manage karta hai?

- Application code
- Function configuration
- IAM permissions
- Environment variables
- Application data
- Code dependencies
- Monitoring aur error handling
- Secure coding

### AWS example — AWS Lambda

Customer Lambda function mein code upload karta hai aur execution trigger define karta hai. Event aane par AWS:

1. required compute environment provide karta hai;
2. function execute karta hai;
3. demand ke mutabiq resources scale karta hai;
4. underlying runtime aur servers manage karta hai;
5. usage ke mutabiq billing calculate karta hai.

```text
Event → Lambda function trigger → Code execute → Result
```

### Serverless ka asal matlab

**Serverless ka matlab yeh nahi ke servers maujood nahi hote.**

Servers background mein zaroor hote hain, lekin:

- customer unhein directly provision nahi karta;
- customer operating system patch nahi karta;
- customer server capacity manually select nahi karta;
- AWS underlying infrastructure manage karta hai;
- service demand ke mutabiq automatically scale kar sakti hai.

Servers ki details ko customer se chhupane ko **server abstraction** kehte hain.

### Important point

Serverless mein infrastructure management kam hoti hai, lekin customer ki security responsibility khatam nahi hoti. Customer ko code, IAM permissions, data protection, secrets, logging aur application behaviour secure rakhna hota hai.

---

## Responsibility comparison

| Component | IaaS | PaaS / Managed Platform | SaaS | Serverless |
|---|---|---|---|---|
| Physical data center | AWS | AWS | Provider | AWS |
| Physical servers | AWS | AWS | Provider | AWS |
| Virtualization | AWS | AWS | Provider | AWS |
| Guest operating system | Customer | Provider | Provider | AWS |
| Runtime | Customer | Mostly provider | Provider | AWS |
| Application code | Customer | Customer | Provider | Customer |
| Application data | Customer | Customer | Customer | Customer |
| Users and access | Shared | Shared | Shared | Shared |
| Scaling | Mostly customer | Mostly provider | Provider | Automatic / provider-managed |
| OS patching | Customer | Provider | Provider | AWS |

> **Shared** ka matlab hai ke provider service ki security provide karta hai, lekin customer ko identities, permissions, configurations aur data access sahi tarah manage karna hota hai.

## Service-selection examples

### EC2 kab choose karein?

EC2 tab useful hai jab:

- operating system par full control chahiye;
- custom software install karna ho;
- specific networking ya host configuration chahiye;
- legacy application run karni ho.

### Managed platform kab choose karein?

Managed platform tab useful hai jab:

- server administration kam karni ho;
- application deployment par focus karna ho;
- built-in scaling aur platform management chahiye;
- team infrastructure ke bajaye code par focus karna chahti ho.

### SaaS kab choose karein?

SaaS tab useful hai jab:

- ready application chahiye;
- development ya server management nahi karni;
- users ko jaldi service deni ho;
- standard application features business requirement puri karte hon.

### Serverless kab choose karein?

Serverless tab useful hai jab:

- event-driven application banani ho;
- traffic irregular ya unpredictable ho;
- infrastructure management kam karni ho;
- automatic scaling chahiye;
- short-running functions ya API backends execute karne hon.

## Interview-ready difference

### IaaS vs PaaS

- IaaS mein customer operating system aur runtime manage karta hai.
- PaaS mein provider operating system aur platform manage karta hai.
- IaaS zyada control deta hai, lekin zyada management mangta hai.
- PaaS management kam karta hai, lekin platform-level control bhi kam hota hai.

### PaaS vs SaaS

- PaaS developers ko apni application build aur deploy karne ka platform deta hai.
- SaaS end users ko ready-made application deta hai.
- PaaS mein customer ka application code hota hai.
- SaaS mein application code provider manage karta hai.

### IaaS vs Serverless

- IaaS mein customer virtual server, operating system aur capacity manage karta hai.
- Serverless mein AWS underlying servers, runtime aur scaling manage karta hai.
- IaaS long-running aur highly customized workloads ke liye useful ho sakta hai.
- Serverless event-driven aur automatically scaling workloads ke liye useful hota hai.

## One-line summary

- **IaaS:** Infrastructure AWS ki; guest OS, patches, application aur data customer ke.
- **PaaS:** Platform provider ka; application code, configuration aur data customer ke.
- **SaaS:** Ready application provider ki; customer users, settings aur apna data manage karta hai.
- **Serverless:** Code aur configuration customer ki; servers, runtime provisioning aur scaling AWS ki.

## Quick memory formula

```text
IaaS       = Rent infrastructure
PaaS       = Use a managed application platform
SaaS       = Use a ready application
Serverless = Run code without managing servers
```

## Final takeaway

Kisi bhi cloud service ko select karte waqt sirf features nahi dekhne chahiye. Yeh bhi samajhna chahiye ke us service mein **control kis ke paas hai**, **management kaun karega**, aur **security ki kaunsi zimmedari customer ke paas rahegi**.

Managed ya serverless service use karne se customer ki responsibility kam ho sakti hai, lekin customer apne data, identities, permissions, configurations aur application security ka zimmedar phir bhi rehta hai.
