# Study Notes: The "Interesting Octet" Concept & `/20` Subnetting

## 1. What is the "Interesting Octet"?

In IPv4 subnetting, the **Interesting Octet** is the specific octet (out of the 4 octets in an IP address) where the subnet boundary actually falls. 

It is the octet that contains a mixture of both **network bits (`1`s)** and **host bits (`0`s)**. All calculations for **Block Size (Step Size)** are applied directly to this octet, while all octets to the right become `0` for the Network ID and `255` for the Broadcast Address.

---

## 2. Determining the Interesting Octet for `/20`

An IPv4 address consists of 32 bits divided into 4 octets (8 bits each):

$$\text{Octet 1 (8 bits)} + \text{Octet 2 (8 bits)} + \text{Octet 3 (8 bits)} + \text{Octet 4 (8 bits)} = 32 \text{ bits}$$

For a **`/20`** CIDR prefix, we count 20 network bits from left to right:

* **1st Octet:** 8 bits $\rightarrow$ Fully Network (`11111111` = `255`)
* **2nd Octet:** 8 bits $\rightarrow$ Fully Network (`11111111` = `255`)
* **3rd Octet:** 4 bits $\rightarrow$ **Partial / Mixed** (`11110000` = `240`) $\rightarrow$ **INTERESTING OCTET**
* **4th Octet:** 0 bits $\rightarrow$ Fully Host (`00000000` = `0`)

### Subnet Mask Representations for `/20`:
* **Dotted Decimal:** `255.255.240.0`
* **Binary:** `11111111 . 11111111 . 11110000 . 00000000`

---

## 3. Block Size (Magic Number) Calculation

To determine the step size between subnets, apply the standard formula to the **Interesting Octet (3rd Octet)**:

$$\text{Block Size} = 256 - \text{Interesting Octet Subnet Mask Value}$$

$$\text{Block Size} = 256 - 240 = \mathbf{16}$$

Since the 3rd octet is the interesting octet, the subnets increment by **16 in the 3rd octet** (`.0`, `.16`, `.32`, `.48`, `.64`, etc.).

---

## 4. Subnet Ranges Visualization (`10.0.0.0/20`)

| Subnet # | Network ID | Usable Host Range | Broadcast Address |
| :--- | :--- | :--- | :--- |
| **Subnet 1** | `10.0.0.0` | `10.0.0.1` – `10.0.15.254` | `10.0.15.255` |
| **Subnet 2** | `10.0.16.0` | `10.0.16.1` – `10.0.31.254` | `10.0.31.255` |
| **Subnet 3** | `10.0.32.0` | `10.0.32.1` – `10.0.47.254` | `10.0.47.255` |
| **Subnet 4** | `10.0.48.0` | `10.0.48.1` – `10.0.63.254` | `10.0.63.255` |

---

## 5. Quick Reference Rule to Spot the Interesting Octet

| Prefix Range | Interesting Octet | Subnet Mask Format | Increments Happen In |
| :--- | :--- | :--- | :--- |
| **`/1` to `/8`** | **1st Octet** | `X.0.0.0` | 1st Octet |
| **`/9` to `/16`** | **2nd Octet** | `255.X.0.0` | 2nd Octet |
| **`/17` to `/24`** | **3rd Octet** | `255.255.X.0` | 3rd Octet |
| **`/25` to `/32`** | **4th Octet** | `255.255.255.X` | 4th Octet |
