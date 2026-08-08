# Subnetting Study Notes (Roman Urdu)

Yeh study notes aap ko IPv4 Subnetting, Network ID, Subnet Mask, CIDR notation, aur Subnet Breaking (/25, /26, /27) ko aasan Roman Urdu mein samajhne mein madad karengi.

---

## 1. Bunyadi Terms (Basic Concepts)

* **Network ID (Network Address):** Yeh network ka pehla IP address hota hai jo poore network ki pehchan (identity) hota hai. Yeh kisi individual device (host) ko assign nahi kiya ja sakta.
* **Subnet Mask:** Yeh batata hai ke IP address ka kitna hissa **Network** ka hai aur kitna **Host** (devices) ka hai.
* **Prefix Length (CIDR Notation):** Slash (`/`) ke baad wala number (jaise `/24`) batata hai ke kitni bits Network portion ke liye fixed hain.
* **First Usable Host IP:** Network ID se agla IP address (`Network ID + 1`).
* **Last Usable Host IP:** Broadcast Address se pehla IP address (`Broadcast ID - 1`).
* **Broadcast Address:** Network ka aakhri IP address jo network ke tamaam devices ko aik sath message/data bhejne ke liye istemal hota hai. Yeh bhi kisi device ko assign nahi hota.

---

## 2. Initial Examples Ka Analysis

### Subnet 1: `10.0.1.0/24`
* **Network ID:** `10.0.1.0`
* **Prefix Mask:** `/24`
* **Subnet Mask:** `255.255.255.0` (Binary: `11111111.11111111.11111111.00000000`)
* **First Usable IP:** `10.0.1.1`
* **Last Usable IP:** `10.0.1.254`
* **Broadcast IP:** `10.0.1.255`
* **Total IPs:** $2^8 = 256$
* **Usable Host IPs:** $256 - 2 = 254$

### Subnet 2: `10.0.0.0/24`
* **Network ID:** `10.0.0.0`
* **Prefix Mask:** `/24`
* **Subnet Mask:** `255.255.255.0`
* **First Usable IP:** `10.0.0.1`
* **Last Usable IP:** `10.0.0.254`
* **Broadcast IP:** `10.0.0.255`
* **Total IPs:** $256$
* **Usable Host IPs:** $254$

> **Khas Baat:** Kyun ke `/24` mein pehli 24 bits (pehlay 3 octets) network ke hotay hain, is liye `10.0.1.x` aur `10.0.0.x` do alag networks hain. Unhe apas mein communicate karne ke liye **Router** ki zaroorat hoti hai.

---

## 3. Subnetting Ka Usool (Borrowing Bits Concept)

Jab hum aik bare network (jaise `/24`) ko chote subnets mein divide karte hain, toh hum **Host bits** se bits borrow karke **Network prefix** mein add karte hain.

* **Formula for Total IPs per Subnet:** $2^{(32 - 	ext{Prefix})}$
* **Formula for Usable IPs:** $2^{(32 - 	ext{Prefix})} - 2$ (2 kam kyun ke 1 Network ID aur 1 Broadcast Address hota hai)
* **Formula for Number of Subnets:** $2^{(	ext{Borrowed Bits})}$

---

## 4. `/24` Network ko `/25` Subnets mein Torna

Jab hum `/24` se `/25` par jaate hain, toh hum **1 bit borrow** karte hain ($24 + 1 = 25$).

* **Subnet Mask:** `255.255.255.128` (`11111111.11111111.11111111.10000000`)
* **Block Size (IPs per subnet):** $256 / 2 = 128$
* **Total Subnets Created:** $2^1 = 2$ subnets

| Subnet Name | Network ID | First Usable Host | Last Usable Host | Broadcast Address |
| :--- | :--- | :--- | :--- | :--- |
| **Subnet A** | `10.0.0.0/25` | `10.0.0.1` | `10.0.0.126` | `10.0.0.127` |
| **Subnet B** | `10.0.0.128/25` | `10.0.0.129` | `10.0.0.254` | `10.0.0.255` |

[More Explanation Click here](./md/Subnetting_24_to_25_Explanation_Roman_Urdu.md)

---

## 5. `/24` Network ko `/26` Subnets mein Torna

Jab hum `/24` se `/26` par jaate hain, toh hum **2 bits borrow** karte hain ($24 + 2 = 26$).

* **Subnet Mask:** `255.255.255.192` (`11111111.11111111.11111111.11000000`)
* **Block Size (IPs per subnet):** $256 / 4 = 64$
* **Total Subnets Created:** $2^2 = 4$ subnets

| Subnet Name | Network ID | First Usable Host | Last Usable Host | Broadcast Address |
| :--- | :--- | :--- | :--- | :--- |
| **Subnet 1** | `10.0.0.0/26` | `10.0.0.1` | `10.0.0.62` | `10.0.0.63` |
| **Subnet 2** | `10.0.0.64/26` | `10.0.0.65` | `10.0.0.126` | `10.0.0.127` |
| **Subnet 3** | `10.0.0.128/26` | `10.0.0.129` | `10.0.0.190` | `10.0.0.191` |
| **Subnet 4** | `10.0.0.192/26` | `10.0.0.193` | `10.0.0.254` | `10.0.0.255` |

---

## 6. Subnetting Quick Reference Table

| Prefix | Subnet Mask | Total Subnets (from /24) | Block Size | Usable Hosts / Subnet | Main Usage Case |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **/24** | `255.255.255.0` | 1 | 256 | 254 | Medium LAN Networks |
| **/25** | `255.255.255.128` | 2 | 128 | 126 | Large Department subnets |
| **/26** | `255.255.255.192` | 4 | 64 | 62 | Standard office subnets |
| **/27** | `255.255.255.224` | 8 | 32 | 30 | Small teams or server pools |
| **/28** | `255.255.255.240` | 16 | 16 | 14 | Very small teams / isolated VLANs |
| **/30** | `255.255.255.252` | 64 | 4 | 2 | Point-to-Point Router links |

---

## 7. Important Exam / Interview Tips

1. **Subnet Mask Yaad Rakhne Ka Tarika (Last Octet Value):**
   * `/25` = 128
   * `/26` = 128 + 64 = 192
   * `/27` = 192 + 32 = 224
   * `/28` = 224 + 16 = 240
   * `/29` = 240 + 8 = 248
   * `/30` = 248 + 4 = 252

2. **Block Size Formula:**
   * Block Size = `256 - Last Octet of Subnet Mask`
   * Example for `/26`: $256 - 192 = 64$. Subnets: 0, 64, 128, 192.

3. **Usable IPs Formula:**
   * Always subtract 2 from Total IPs ($2^H - 2$) for Network ID & Broadcast Address.
