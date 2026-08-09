# Study Notes: Variable Length Subnet Masking (VLSM)

## Question
**What is the main benefit of Variable Length Subnet Masking (VLSM)?**

---

## Correct Answer

**Correct Option:** Reduces IP address wastage and allows creating subnets of various sizes.

> **Note (On the Quiz Screenshot):** The option *"It only works with IPv6"* was selected in the screenshot, which is **incorrect**. VLSM was specifically created to prevent IPv4 address wastage.

---

## Detailed Explanation

### 1. What is VLSM (Variable Length Subnet Masking)?
In standard subnetting (known as FLSM - Fixed Length Subnet Masking), an entire network block is divided into equal-sized subnets.

In contrast, **VLSM** is a networking technique that allows you to divide a single network block into subnets of **different sizes (using different CIDR prefixes / subnet masks)** based on actual host requirements.

### 2. Practical Example (How it reduces wastage)
Suppose you have a **`10.0.0.0/24`** network block (Total 256 IP addresses):

* **Sales Department (50 Hosts):** Assigned a `/26` subnet (64 IPs).
* **IT Department (20 Hosts):** Assigned a `/27` subnet (32 IPs).
* **Router-to-Router Link (2 Hosts):** Assigned a `/30` subnet (4 IPs).

**FLSM vs VLSM Difference:**
* **With FLSM:** You would have to allocate a 64-IP subnet even for a 2-host router link, wasting 60 IPs.
* **With VLSM:** You allocate only a 4-IP subnet for the link, saving 60 IP addresses for future use.

---

## Analysis of Quiz Options

* **Option 1: Reduces IP address wastage and allows creating subnets of various sizes**  
  $ightarrow$ **Correct.** This is the primary and most significant purpose of VLSM.

* **Option 2: It does not allow the use of routers at all**  
  $ightarrow$ **Incorrect.** VLSM works alongside classless routing protocols (such as OSPF, EIGRP, and RIPv2).

* **Option 3: It only works with IPv6**  
  $ightarrow$ **Incorrect.** VLSM was primarily designed to mitigate IPv4 address exhaustion.

* **Option 4: It increases IP address speed**  
  $ightarrow$ **Incorrect.** VLSM is used for IP address allocation and network organization, not speed optimization.
