# Study Notes: Understanding IPv4 `/20` Subnetting & CIDR Notation

## 1. Executive Summary & Core Properties

In IPv4 networking, **`/20`** in Classless Inter-Domain Routing (CIDR) notation specifies that **20 bits** are dedicated to the **network portion**, leaving **12 bits** for **host addresses**.

```
  Octet 1 (8 bits)       Octet 2 (8 bits)       Octet 3 (8 bits)       Octet 4 (8 bits)
┌──────────────────────┬──────────────────────┬──────────────────────┬──────────────────────┐
│  1  1  1  1  1  1  1 │  1  1  1  1  1  1  1 │  1  1  1  1  0  0  0 │  0  0  0  0  0  0  0 │
└──────────────────────┴──────────────────────┴──────────────────────┴──────────────────────┘
◄───────────────── Network Portion (20 bits) ────────────────►◄────── Host Portion (12 bits) ──────►
```

### Key Metrics Table

| Property | Value | Calculation / Explanation |
| :--- | :--- | :--- |
| **CIDR Prefix** | `/20` | 20 network bits |
| **Subnet Mask** | `255.255.240.0` | `11111111.11111111.11110000.00000000` |
| **Total IP Addresses** | **4,096** | $2^{12} = 4,096$ |
| **Usable Host Addresses** | **4,094** | $2^{12} - 2 = 4,094$ *(minus Network ID and Broadcast)* |
| **Wildcard Mask** | `0.0.15.255` | Inverted subnet mask (`255.255.255.255 - 255.255.240.0`) |
| **Interesting Octet** | **3rd Octet** | Contains mixed network and host bits (`240`) |
| **Block Size (Step Size)** | **16** | $256 - 240 = 16$ |

---

## 2. Breaking Down the Subnet Mask

An IPv4 address consists of 32 bits divided into four 8-bit octets:

$$	ext{Octet 1 (8 bits)} + 	ext{Octet 2 (8 bits)} + 	ext{Octet 3 (8 bits)} + 	ext{Octet 4 (8 bits)} = 32 	ext{ bits}$$

Counting 20 network bits from left to right:
* **1st Octet:** 8 bits $ightarrow$ `11111111` = **255**
* **2nd Octet:** 8 bits $ightarrow$ `11111111` = **255**
* **3rd Octet:** 4 bits $ightarrow$ `11110000` = **240** *(Interesting Octet)*
* **4th Octet:** 0 bits $ightarrow$ `00000000` = **0**

Thus, the standard dotted-decimal subnet mask is **`255.255.240.0`**.

---

## 3. Block Size (Magic Number) Calculation

The **Block Size** determines the increment step between consecutive subnets. It is calculated using the value in the interesting octet (the 3rd octet):

$$	ext{Block Size} = 256 - 240 = \mathbf{16}$$

This means subnets increment by **16 in the 3rd octet** (e.g., `10.0.0.0`, `10.0.16.0`, `10.0.32.0`, etc.).

---

## 4. How Many Subnets Can You Create?

The total number of `/20` subnets depends on the **parent network block** being divided, calculated using the formula:

$$	ext{Total Subnets} = 2^n \quad (	ext{where } n = 	ext{Target Prefix} - 	ext{Original Prefix})$$

### Common Parent Network Scenarios:

| Parent Network Block | Original Prefix | Borrowed Bits ($n$) | Formula | Number of `/20` Subnets |
| :--- | :---: | :---: | :---: | :---: |
| **Class A Block** (`10.0.0.0/8`) | `/8` | $20 - 8 = 12$ | $2^{12}$ | **4,096 Subnets** |
| **Class B Block** (`172.16.0.0/12`) | `/12` | $20 - 12 = 8$ | $2^8$ | **256 Subnets** |
| **Standard Class B** (`172.16.0.0/16`) | `/16` | $20 - 16 = 4$ | $2^4$ | **16 Subnets** |
| **`/18` Supernet** | `/18` | $20 - 18 = 2$ | $2^2$ | **4 Subnets** |
| **`/19` Block** | `/19` | $20 - 19 = 1$ | $2^1$ | **2 Subnets** |

---

## 5. Practical Subnetting Example (`10.0.0.0/16` divided into `/20` subnets)

Subnetting `10.0.0.0/16` into `/20` networks yields **16 subnets**, stepping forward by 16 in the 3rd octet:

| Subnet # | Network ID | Usable Host IP Range | Broadcast Address |
| :---: | :--- | :--- | :--- |
| **1** | `10.0.0.0` | `10.0.0.1` – `10.0.15.254` | `10.0.15.255` |
| **2** | `10.0.16.0` | `10.0.16.1` – `10.0.31.254` | `10.0.31.255` |
| **3** | `10.0.32.0` | `10.0.32.1` – `10.0.47.254` | `10.0.47.255` |
| **4** | `10.0.48.0` | `10.0.48.1` – `10.0.63.254` | `10.0.63.255` |
| **5** | `10.0.64.0` | `10.0.64.1` – `10.0.79.254` | `10.0.79.255` |
| **...** | ... | ... | ... |
| **16** | `10.0.240.0` | `10.0.240.1` – `10.0.255.254` | `10.0.255.255` |

---

## 6. Real-World Applications & Industry Use Cases

A `/20` network provides 4,094 usable host IP addresses, making it a standard choice for medium-to-large IT environments:

1. **AWS / Cloud Infrastructure VPCs:**
   * Popular sizing choice for medium-sized Virtual Private Clouds (VPCs).
   * Allows network engineers to subdivide the VPC into multiple `/24` tier subnets (e.g., Public, Application, Database tiers across multiple Availability Zones).

2. **Enterprise Corporate Campuses:**
   * Used for central offices housing thousands of end-user workstations, VoIP phones, Wi-Fi access points, and printers under a single summary route.

3. **Data Center Server Pods:**
   * Accommodates dense virtualization hosts, container orchestration clusters (Kubernetes worker node pools), and storage networks.
