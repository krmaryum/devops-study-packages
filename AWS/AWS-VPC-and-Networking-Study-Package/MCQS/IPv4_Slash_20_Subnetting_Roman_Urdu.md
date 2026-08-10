# Study Notes: IPv4 `/20` Subnetting Aur CIDR Notation (Roman Urdu)

## 1. Executive Summary Aur Bunyadi Properties

IPv4 networking mein, Classless Inter-Domain Routing (CIDR) notation ka **`/20`** yeh batata hai ke **20 bits network portion** ke liye dedicated hain, jabke baaqi **12 bits host addresses** (devices) ke liye bach jaate hain.

```
  Octet 1 (8 bits)       Octet 2 (8 bits)       Octet 3 (8 bits)       Octet 4 (8 bits)
┌──────────────────────┬──────────────────────┬──────────────────────┬──────────────────────┐
│  1  1  1  1  1  1  1 │  1  1  1  1  1  1  1 │  1  1  1  1  0  0  0 │  0  0  0  0  0  0  0 │
└──────────────────────┴──────────────────────┴──────────────────────┴──────────────────────┘
◄───────────────── Network Portion (20 bits) ────────────────►◄────── Host Portion (12 bits) ──────►
```

### Key Metrics Table

| Property | Value | Hisab / Wazahat |
| :--- | :--- | :--- |
| **CIDR Prefix** | `/20` | 20 network bits |
| **Subnet Mask** | `255.255.240.0` | `11111111.11111111.11110000.00000000` |
| **Total IP Addresses** | **4,096** | $2^{12} = 4,096$ |
| **Usable Host IPs** | **4,094** | $2^{12} - 2 = 4,094$ *(Network ID aur Broadcast minus karke)* |
| **Wildcard Mask** | `0.0.15.255` | Inverted subnet mask (`255.255.255.255 - 255.255.240.0`) |
| **Interesting Octet** | **3rd Octet** | Is octet mein mixed network aur host bits hain (`240`) |
| **Block Size (Step Size)** | **16** | $256 - 240 = 16$ |

---

## 2. Subnet Mask Ki Breakdown

Ek IPv4 address mein kul 32 bits hote hain jo 4 octets (har octet 8 bits) mein divided hote hain:

$$	ext{Octet 1 (8 bits)} + 	ext{Octet 2 (8 bits)} + 	ext{Octet 3 (8 bits)} + 	ext{Octet 4 (8 bits)} = 32 	ext{ bits}$$

Left se right 20 network bits count karne par:
* **1st Octet:** 8 bits $ightarrow$ `11111111` = **255**
* **2nd Octet:** 8 bits $ightarrow$ `11111111` = **255**
* **3rd Octet:** 4 bits $ightarrow$ `11110000` = **240** *(Interesting Octet)*
* **4th Octet:** 0 bits $ightarrow$ `00000000` = **0**

Is liye iska standard dotted-decimal subnet mask **`255.255.240.0`** banta hai.

---

## 3. Block Size (Magic Number) Ka Hisab

**Block Size** yeh decide karta hai ke ek subnet se aglay subnet tak kitna jump (increment) hoga. Iska hisab 3rd octet ki value se lagaya jata hai:

$$	ext{Block Size} = 256 - 240 = \mathbf{16}$$

Iska matlab hai ke har naya subnet **3rd octet mein 16 ke hisab se barhega** (jaise: `10.0.0.0`, `10.0.16.0`, `10.0.32.0` wagheira).

---

## 4. Aap Kitney Subnets Banaye Jaa Sakte Hain?

Kul kitney `/20` subnets banenge, yeh is baat par depend karta hai ke aapka **parent network block** (shuruaati network) kya hai. Iska formula yeh hai:

$$	ext{Total Subnets} = 2^n \quad (	ext{jahan } n = 	ext{Target Prefix} - 	ext{Original Prefix})$$

### Common Parent Network Scenarios:

| Parent Network Block | Original Prefix | Borrowed Bits ($n$) | Formula | `/20` Subnets Ki Tadad |
| :--- | :---: | :---: | :---: | :---: |
| **Class A Block** (`10.0.0.0/8`) | `/8` | $20 - 8 = 12$ | $2^{12}$ | **4,096 Subnets** |
| **Class B Block** (`172.16.0.0/12`) | `/12` | $20 - 12 = 8$ | $2^8$ | **256 Subnets** |
| **Standard Class B** (`172.16.0.0/16`) | `/16` | $20 - 16 = 4$ | $2^4$ | **16 Subnets** |
| **`/18` Supernet** | `/18` | $20 - 18 = 2$ | $2^2$ | **4 Subnets** |
| **`/19` Block** | `/19` | $20 - 19 = 1$ | $2^1$ | **2 Subnets** |

---

## 5. Subnetting Ki Practical Example (`10.0.0.0/16` ko `/20` mein divide karna)

Jab aap `10.0.0.0/16` ko `/20` subnets mein divide karte hain, toh kul **16 subnets** bante hain aur 3rd octet mein 16 ka increment hota hai:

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

## 6. Real-World Applications (Aam Istemal)

Ek `/20` network mein 4,094 usable IP addresses milti hain, jo medium-to-large IT environments ke liye behtareen hain:

1. **AWS / Cloud Infrastructure VPCs:**
   * Cloud mein Virtual Private Clouds (VPCs) ke liye istemal hota hai.
   * Is se network engineers apne VPC ko chhote `/24` subnets (Public, Application, Database tiers) mein asani se taqseem kar sakte hain.

2. **Enterprise Corporate Campuses:**
   * Badi companies ke offices jahan hazaron workstations, IP phones, aur Wi-Fi devices ko ek hi summary route ke tehat connect karna ho.

3. **Data Center Server Pods:**
   * Large virtualization environments, Kubernetes clusters, aur server pools ke liye perfect block size hai.
