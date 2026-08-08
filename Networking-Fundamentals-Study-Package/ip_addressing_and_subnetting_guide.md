# Comprehensive Guide to IP Addressing & Subnetting

## 1. Overview of IPv4 Address Classes

Historically, IPv4 addresses were divided into **five classes** (A, B, C, D, and E) based on the value of their first octet (the first 8 bits). This system, known as **Classful Addressing**, determines how an IP address is split between the **Network ID** and the **Host ID**.

### Classful Address Table

| Class | First Octet Range | Leading Bits | Default Subnet Mask | Network / Host Split | Purpose / Max Hosts |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Class A** | `1.0.0.0` – `126.255.255.255` | `0` | `255.0.0.0` (/8) | 8 bits Net / 24 bits Host | Very large networks ($2^{24}-2 = 16,777,214$ hosts/net) |
| **Class B** | `128.0.0.0` – `191.255.255.255` | `10` | `255.255.0.0` (/16) | 16 bits Net / 16 bits Host | Medium networks ($2^{16}-2 = 65,534$ hosts/net) |
| **Class C** | `192.0.0.0` – `223.255.255.255` | `110` | `255.255.255.0` (/24) | 24 bits Net / 8 bits Host | Small networks ($2^{8}-2 = 254$ hosts/net) |
| **Class D** | `224.0.0.0` – `239.255.255.255` | `1110` | N/A | N/A | Reserved for **Multicasting** |
| **Class E** | `240.0.0.0` – `255.255.255.255` | `1111` | N/A | N/A | Reserved for **Research & Experimental** |

*Note: 2 addresses are subtracted from hosts per network to account for the **Network Address** (all host bits 0) and the **Broadcast Address** (all host bits 1).*

### Private IP Address Ranges (RFC 1918)

Private IP addresses are non-routable over the public Internet and are reserved for local area networks (LANs):

* **Class A Private:** `10.0.0.0` – `10.255.255.255` (`10.0.0.0/8`)
* **Class B Private:** `172.16.0.0` – `172.31.255.255` (`172.16.0.0/12`)
* **Class C Private:** `192.168.0.0` – `192.168.255.255` (`192.168.0.0/16`)

### Special & Reserved Ranges

* **Loopback / Localhost:** `127.0.0.0` – `127.255.255.255` (used by a host to send network traffic to itself; e.g., `127.0.0.1`).
* **APIPA (Automatic Private IP):** `169.254.0.0` – `169.254.255.255` (automatically assigned by OS when DHCP is unreachable).

---

## 2. Understanding CIDR Notation

**Classless Inter-Domain Routing (CIDR)** replaces traditional IP classes with a flexible system where a network prefix length specifies how many bits belong to the network portion of an IP address.

CIDR notation appends a slash and a bit length to an IP address (for example, `192.168.1.0/24`).

An IPv4 address consists of **32 bits**, divided into 4 octets (8 bits each). The number after the slash (`/N`) indicates how many bits are allocated to the **Network ID**. The remaining bits ($32 - N$) belong to the **Host ID**.

* **/24** $ightarrow$ First 24 bits are network, remaining 8 bits are host.
* **/16** $ightarrow$ First 16 bits are network, remaining 16 bits are host.
* **/30** $ightarrow$ First 30 bits are network, remaining 2 bits are host (commonly used for point-to-point links).

### CIDR Reference Table

| CIDR Prefix | Binary Subnet Mask | Decimal Subnet Mask | Total IPs | Usable Hosts ($2^H - 2$) |
| :--- | :--- | :--- | :--- | :--- |
| **/24** | `11111111.11111111.11111111.00000000` | `255.255.255.0` | 256 | 254 |
| **/25** | `11111111.11111111.11111111.10000000` | `255.255.255.128` | 128 | 126 |
| **/26** | `11111111.11111111.11111111.11000000` | `255.255.255.192` | 64 | 62 |
| **/27** | `11111111.11111111.11111111.11100000` | `255.255.255.224` | 32 | 30 |
| **/28** | `11111111.11111111.11111111.11110000` | `255.255.255.240` | 16 | 14 |

---

## 3. Core Subnet Formulas

To calculate subnets manually, use these basic formulas:

1. **Host Bits ($H$):** 
   $$H = 32 - 	ext{CIDR Prefix}$$
2. **Total IP Addresses:** 
   $$	ext{Total IPs} = 2^H$$
3. **Usable Host IPs:** 
   $$	ext{Usable Hosts} = 2^H - 2$$ *(Subtract 2 for Network ID and Broadcast ID)*
4. **Block Size (Magic Number):** 
   $$	ext{Block Size} = 256 - 	ext{Interesting Octet Decimal Value}$$

---

## 4. Step-by-Step Subnetting Examples

### Example 1: Finding Network Details for `192.168.10.130/26`

1. **Calculate Host Bits ($H$):**
   $$H = 32 - 26 = 6 	ext{ bits}$$

2. **Find Total & Usable IPs:**
   * Total IPs: $2^6 = 64$
   * Usable Hosts: $64 - 2 = 62$

3. **Determine the Subnet Mask:**
   A `/26` prefix covers 3 full octets (24 bits) plus 2 bits in the 4th octet (`11000000` in binary = $128 + 64 = 192$).
   * **Subnet Mask:** `255.255.255.192`

4. **Find the Block Size:**
   $$	ext{Block Size} = 256 - 192 = 64$$
   The network increments in steps of 64 in the 4th octet: `0`, `64`, `128`, `192`...

5. **Identify the Range for `192.168.10.130`:**
   Since 130 falls between 128 and 191:
   * **Network ID:** `192.168.10.128` (First IP in the block)
   * **First Usable Host:** `192.168.10.129`
   * **Last Usable Host:** `192.168.10.190`
   * **Broadcast ID:** `192.168.10.191` (Last IP before the next block at 192)

---

### Example 2: Subnetting a `/24` into Smaller Networks

**Goal:** Divide `10.0.0.0/24` into subnets that can each hold at least 20 hosts.

1. **Determine Needed Host Bits:**
   To accommodate 20 usable hosts, solve $2^H - 2 \ge 20$:
   * $2^4 - 2 = 14$ (Too small)
   * $2^5 - 2 = 30$ (Sufficient)
   * **Host bits required ($H$):** 5

2. **Find the New CIDR Prefix:**
   $$	ext{New Prefix} = 32 - 5 = /27$$

3. **Calculate Subnet Capacity:**
   * Each `/27` subnet provides 32 total IPs ($2^5$) and 30 usable host IPs.
   * A `/24` (256 addresses) split into `/27` (32 addresses per block) yields:
     $$rac{256}{32} = 8 	ext{ subnets}$$

4. **Subnet Layout:**
   * **Subnet 1:** `10.0.0.0/27` (Usable: `10.0.0.1` – `10.0.0.30`, Broadcast: `10.0.0.31`)
   * **Subnet 2:** `10.0.0.32/27` (Usable: `10.0.0.33` – `10.0.0.62`, Broadcast: `10.0.0.63`)
   * **Subnet 3:** `10.0.0.64/27` (Usable: `10.0.0.65` – `10.0.0.94`, Broadcast: `10.0.0.95`)
   * *...and so on up to `10.0.0.224/27`.*
