# Study Notes: "Interesting Octet" Ka Concept Aur `/20` Subnetting

## 1. "Interesting Octet" Kya Hota Hai?

IPv4 Subnetting mein **Interesting Octet** woh khas octet (4 octets mein se) hota hai jahan subnet ki boundary aakar girti hai.

Yeh woh octet hota hai jisme **network bits (`1`s)** aur **host bits (`0`s)** dono mix hote hain. **Block Size (Step Size)** ki tamam calculations isi octet par apply hoti hain, jabke iske daayein (right) taraf ke tamam octets Network ID ke liye `0` aur Broadcast Address ke liye `255` ho jaate hain.

---

## 2. `/20` Ke Liye Interesting Octet Maloom Karna

Ek IPv4 address 32 bits par mushtamil hota hai jo 4 octets mein taqseem hote hain (har octet mein 8 bits):

$$\text{Octet 1 (8 bits)} + \text{Octet 2 (8 bits)} + \text{Octet 3 (8 bits)} + \text{Octet 4 (8 bits)} = 32 \text{ bits}$$

**`/20`** CIDR prefix ke liye, hum baayein se daayein (left to right) 20 network bits count karte hain:

* **1st Octet:** 8 bits $\rightarrow$ Poori Network Bits (`11111111` = `255`)
* **2nd Octet:** 8 bits $\rightarrow$ Poori Network Bits (`11111111` = `255`)
* **3rd Octet:** 4 bits $\rightarrow$ **Partial / Mixed Bits** (`11110000` = `240`) $\rightarrow$ **INTERESTING OCTET**
* **4th Octet:** 0 bits $\rightarrow$ Poori Host Bits (`00000000` = `0`)

### `/20` Ke Subnet Mask Formats:
* **Dotted Decimal:** `255.255.240.0`
* **Binary:** `11111111 . 11111111 . 11110000 . 00000000`

---

## 3. Block Size (Magic Number) Ki Calculation

Subnets ke darmeyan step size maloom karne ke liye, standard formula sirf **Interesting Octet (3rd Octet)** par apply karein:

$$\text{Block Size} = 256 - \text{Interesting Octet Subnet Mask Value}$$

$$\text{Block Size} = 256 - 240 = \mathbf{16}$$

Chunky 3rd octet interesting octet hai, is liye subnets **3rd octet mein 16 ke gaps** se aage barhenge (`.0`, `.16`, `.32`, `.48`, `.64`, wagheira).

---

## 4. Subnet Ranges Visualization (`10.0.0.0/20`)

| Subnet # | Network ID | Usable Host Range | Broadcast Address |
| :--- | :--- | :--- | :--- |
| **Subnet 1** | `10.0.0.0` | `10.0.0.1` – `10.0.15.254` | `10.0.15.255` |
| **Subnet 2** | `10.0.16.0` | `10.0.16.1` – `10.0.31.254` | `10.0.31.255` |
| **Subnet 3** | `10.0.32.0` | `10.0.32.1` – `10.0.47.254` | `10.0.47.255` |
| **Subnet 4** | `10.0.48.0` | `10.0.48.1` – `10.0.63.254` | `10.0.63.255` |

---

## 5. Interesting Octet Pehchan-ne Ka Aasan Tarika

| Prefix Range | Interesting Octet | Subnet Mask Format | Increments Kahan Honge? |
| :--- | :--- | :--- | :--- |
| **`/1` se `/8`** | **1st Octet** | `X.0.0.0` | 1st Octet Mein |
| **`/9` se `/16`** | **2nd Octet** | `255.X.0.0` | 2nd Octet Mein |
| **`/17` se `/24`** | **3rd Octet** | `255.255.X.0` | 3rd Octet Mein |
| **`/25` se `/32`** | **4th Octet** | `255.255.255.X` | 4th Octet Mein |
