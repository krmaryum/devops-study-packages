# Subnetting Notes: Breaking /24 into /25 Subnets (Roman Urdu)

Yeh study note samjhata hai ke jab hum aik `/24` network ko do chote `/25` subnets mein takseem (split) karte hain, toh maths, binary bits, aur IP ranges kaise kaam karti hain.

---

## Example Summary

* **Original Network:** `10.0.0.0/24`
* **Target Prefix:** `/25`
* **Subnet Mask:** `255.255.255.128` (`11111111.11111111.11111111.10000000`)
* **Total Subnets Created:** $2^1 = 2	ext{ subnets}$
* **Block Size (IPs per Subnet):** $256 / 2 = 128	ext{ IPs}$
* **Usable IPs per Subnet:** $128 - 2 = 126	ext{ IPs}$

---

## Detailed Step-by-Step Explanation

### 1. "1 Bit Borrow" Karne Ka Kya Matlab Hai?

IPv4 address mein total **32 bits** hoti hain:
* `/24` ka matlab hai: **24 bits Network ke liye** hain, aur baqi **8 bits Host (devices) ke liye** hain ($32 - 24 = 8$).
* Jab hum `/25` par jaate hain, toh hum **Host ki 8 bits mein se 1 bit udhar (borrow) le kar Network ko de dete hain**.
* Ab Network bits $= 24 + 1 = 25$ ho gayi.
* Host bits $= 8 - 1 = 7$ reh gayi.

---

### 2. Subnet Mask `255.255.255.128` Kaise Bana?

Subnet mask batata hai ke konsi bits `1` (Network) hain aur konsi `0` (Host).

Binary representation dekhein:
* **`/24` Mask:** `11111111.11111111.11111111.00000000` = `255.255.255.0`
* **`/25` Mask:** `11111111.11111111.11111111.10000000` = `255.255.255.128`

Aakhri octet mein pehli bit ko `1` kar diya gaya. Binary mein `10000000` ki value Decimal mein **128** hoti hai. Is liye Subnet Mask **`255.255.255.128`** ban gaya.

---

### 3. Total Subnets ($2^1 = 2$) Kaise Bane?

Jitni bits aap borrow karte hain ($N$), un se $2^N$ subnets bante hain:
* Hum ne **1 bit** borrow ki, is liye: $2^1 = 2	ext{ subnets}$ bane (Subnet A aur Subnet B).

---

### 4. Block Size ($256 / 2 = 128$) Aur Usable IPs ($126$)

* Total IPv4 IP range 256 ki hoti hai (0 se 255).
* Jab 2 barabar hisso mein baanta, toh har subnet ka **Block Size** $= 256 / 2 = 128	ext{ IPs}$ ho gaya.
* **Host bits ka formula:** Har subnet mein total IPs $= 2^7 = 128$ (kyun ke 7 host bits baqi bachi thin).
* **Usable IPs (devices ko assign hone wale):** $128 - 2 = 126	ext{ IPs}$.
  *(2 IPs is liye minus hoti hain kyun ke 1 Network ID hoti hai aur 1 Broadcast Address).*

---

## 5. Donon Subnets Ki Subnetting Range Table

Humara main network `10.0.0.0/24` tha (range `10.0.0.0` se `10.0.0.255`).

| Subnet Name | Network ID | First Usable Host | Last Usable Host | Broadcast Address | Total IPs | Usable IPs |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Subnet A** | `10.0.0.0/25` | `10.0.0.1` | `10.0.0.126` | `10.0.0.127` | 128 | 126 |
| **Subnet B** | `10.0.0.128/25` | `10.0.0.129` | `10.0.0.254` | `10.0.0.255` | 128 | 126 |

---

### Breakdown of Ranges:

#### **Subnet A (Pehla aadha hissa: 0 se 127)**
* **Network ID:** `10.0.0.0` (Pehla IP — Network ki identity)
* **First Usable Host:** `10.0.0.1` (Network ID + 1)
* **Last Usable Host:** `10.0.0.126` (Broadcast Address - 1)
* **Broadcast Address:** `10.0.0.127` (Aakhri IP — Subnet A ke tamaam devices ko message bhejne ke liye)

#### **Subnet B (Doosra aadha hissa: 128 se 255)**
* **Network ID:** `10.0.0.128` (Is subnet ka pehla IP)
* **First Usable Host:** `10.0.0.129` (Network ID + 1)
* **Last Usable Host:** `10.0.0.254` (Broadcast Address - 1)
* **Broadcast Address:** `10.0.0.255` (Is subnet ka aakhri IP)

---

## Quick Summary Checklist

* **Total IPs per Subnet:** 128
* **Usable IPs per Subnet:** 126
* **Subnet Mask:** `255.255.255.128`
* **Subnet A Range:** `10.0.0.0` se `10.0.0.127`
* **Subnet B Range:** `10.0.0.128` se `10.0.0.255`
