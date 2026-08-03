# AWS Service Models — Study Notes

## Introduction

Cloud service models describe which parts of an IT system are managed by the **customer** and which parts are managed by the **cloud provider**, such as AWS.

As we move from IaaS toward PaaS, SaaS, and serverless services, the customer's infrastructure-management responsibility generally decreases while the provider's responsibility increases.

```text
More customer control                               Less customer control
        IaaS  ──────>  PaaS  ──────>  SaaS / Serverless

More customer management                        More provider management
```

## Simple analogy — Preparing food

The service models can be understood through a food-preparation analogy:

- **On-Premises:** You manage the home, kitchen, ingredients, and cooking yourself.
- **IaaS:** You rent the kitchen, but you provide the ingredients and cook the food.
- **PaaS:** The kitchen and ingredients are prepared; you focus on the recipe and final dish.
- **SaaS:** A complete meal is provided; you simply use or consume it.
- **Serverless:** You provide the order or instructions, and the necessary resources are arranged automatically.

---

## 1. IaaS — Infrastructure as a Service

With IaaS, AWS provides the basic computing infrastructure. The customer receives greater control over the virtual server, but also carries greater management responsibility.

### What does AWS manage?

- Physical data centers
- Physical servers
- Physical networking
- Storage hardware
- Virtualization layer

### What does the customer manage?

- Guest operating system
- Operating-system updates and security patches
- Installed packages and software
- Application and application configuration
- Application data
- Users and permissions
- Host firewall
- EC2 security groups and other resource configurations

### AWS example — Amazon EC2

When a customer launches an EC2 instance, AWS provides the physical server and virtualization platform. However, the customer is responsible for configuring, securing, and patching Ubuntu, Amazon Linux, Windows, or another guest operating system running inside the instance.

```text
AWS      → Data center + hardware + virtualization
Customer → Guest OS + patches + software + application + data
```

### Important point

Although an EC2 instance can be started and stopped easily, its guest operating system does not become AWS's responsibility. The customer must manage operating-system updates, hardening, malware protection, installed software, and application security.

---

## 2. PaaS — Platform as a Service

With PaaS, the provider manages the infrastructure, operating system, runtime, and many platform-level operational tasks. The customer can focus more on application code and data instead of server administration.

### What does the provider manage?

- Physical infrastructure
- Virtualization
- Operating system
- Runtime environment
- Platform maintenance
- Many platform availability and scaling tasks

### What does the customer manage?

- Application code
- Application settings
- Application data
- User access
- Application-level security

### AWS examples

- AWS Elastic Beanstalk
- AWS App Runner

### Where does Amazon RDS fit?

Amazon RDS is commonly described as a **managed database service** or **DBaaS — Database as a Service**. For understanding the responsibility model, it can be placed close to PaaS.

AWS generally manages the following RDS components and tasks:

- Underlying database server
- Operating system
- Database software installation
- Automated backup capability
- Many maintenance and patching tasks
- Hardware replacement

The customer generally remains responsible for:

- Database design and schema
- Database users and permissions
- Data
- Queries and application connections
- Available database configuration options
- Backup-retention and maintenance-window settings
- Data-encryption and access decisions

> RDS is a managed database service rather than a general-purpose PaaS. It is best described as having a PaaS-like responsibility model.

---

## 3. SaaS — Software as a Service

SaaS is a ready-to-use software application. The customer does not manage the servers, operating system, runtime, or application source code.

### What does the provider manage?

- Infrastructure
- Operating system
- Runtime
- Application code
- Updates and patches
- Application availability

### What does the customer manage?

- User accounts
- Access permissions
- Application settings
- Customer data
- Safe and appropriate use of the data

### Common examples

- Gmail
- Microsoft 365
- Salesforce
- Zoom

Customers normally use a SaaS application through a web browser or mobile application.

```text
Provider → Manages the complete application and underlying platform
Customer → Manages usage, users, settings, and customer data
```

---

## 4. Serverless

In a serverless model, the customer does not create, patch, or manually scale servers. The customer focuses on application code, events, permissions, and configuration.

### What does AWS manage?

- Physical and virtual servers
- Operating system
- Runtime infrastructure
- Resource provisioning
- Automatic scaling
- Availability of the underlying infrastructure

### What does the customer manage?

- Application code
- Function configuration
- IAM permissions
- Environment variables
- Application data
- Code dependencies
- Monitoring and error handling
- Secure coding

### AWS example — AWS Lambda

The customer uploads code to a Lambda function and defines an execution trigger. When an event occurs, AWS:

1. provides the required compute environment;
2. executes the function;
3. scales resources according to demand;
4. manages the underlying runtime and servers;
5. calculates charges according to usage.

```text
Event → Lambda function triggered → Code executes → Result
```

### What does serverless actually mean?

**Serverless does not mean that servers no longer exist.**

Servers still operate in the background, but:

- the customer does not provision them directly;
- the customer does not patch their operating systems;
- the customer does not manually select server capacity;
- AWS manages the underlying infrastructure;
- the service can scale automatically according to demand.

Hiding the underlying server details from the customer is called **server abstraction**.

### Important point

Serverless reduces infrastructure-management responsibility, but it does not remove the customer's security responsibilities. The customer must still protect application code, IAM permissions, data, secrets, logging configuration, and application behavior.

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
| Scaling | Mostly customer | Mostly provider | Provider | Automatic/provider-managed |
| OS patching | Customer | Provider | Provider | AWS |

> **Shared** means that the provider secures the service infrastructure, while the customer must correctly manage identities, permissions, configurations, and data access.

## Service-selection examples

### When should you choose EC2?

EC2 is useful when:

- you require full control over the operating system;
- you must install custom software;
- you require a specific host or networking configuration;
- you need to run a legacy application.

### When should you choose a managed platform?

A managed platform is useful when:

- you want to reduce server administration;
- you want to focus on application deployment;
- you need built-in scaling and platform management;
- the team prefers to focus on code instead of infrastructure.

### When should you choose SaaS?

SaaS is useful when:

- you need a ready-to-use application;
- you do not want to perform development or server management;
- you need to deliver a service to users quickly;
- the application's standard features meet the business requirements.

### When should you choose serverless?

Serverless is useful when:

- you are building an event-driven application;
- traffic is irregular or unpredictable;
- you want to reduce infrastructure management;
- you require automatic scaling;
- you need to run short-lived functions or API backends.

## Interview-ready differences

### IaaS vs PaaS

- With IaaS, the customer manages the operating system and runtime.
- With PaaS, the provider manages the operating system and platform.
- IaaS provides greater control but requires more management.
- PaaS reduces management but also reduces platform-level control.

### PaaS vs SaaS

- PaaS gives developers a platform on which to build and deploy their applications.
- SaaS gives end users a ready-made application.
- With PaaS, the customer owns and manages the application code.
- With SaaS, the provider manages the application code.

### IaaS vs Serverless

- With IaaS, the customer manages the virtual server, operating system, and capacity.
- With serverless, AWS manages the underlying servers, runtime, and scaling.
- IaaS can be useful for long-running and highly customized workloads.
- Serverless is useful for event-driven and automatically scaling workloads.

## One-line summary

- **IaaS:** AWS manages the infrastructure; the customer manages the guest OS, patches, application, and data.
- **PaaS:** The provider manages the platform; the customer manages application code, configuration, and data.
- **SaaS:** The provider manages the ready-to-use application; the customer manages users, settings, and customer data.
- **Serverless:** The customer manages code and configuration; AWS manages servers, runtime provisioning, and scaling.

## Quick memory formula

```text
IaaS       = Rent infrastructure
PaaS       = Use a managed application platform
SaaS       = Use a ready application
Serverless = Run code without managing servers
```

## Final takeaway

When selecting a cloud service, do not consider features alone. You must also understand **who controls each layer**, **who performs the management**, and **which security responsibilities remain with the customer**.

Using a managed or serverless service can reduce the customer's operational responsibility, but the customer remains responsible for protecting data, identities, permissions, configurations, and application security.
