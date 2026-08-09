# Study Notes: Subnet Mask Conversion (/25 Prefix)

## Question
**Prefix `/25` ka Subnet Mask decimal form mein kya hota hai?**

---

## Correct Answer
**`255.255.255.128`**

---

## Step-by-Step Explanation

### Step 1: Subnet Mask Bits Structure
IPv4 address mein total **32 bits** hoti hain jo 4 octets (8-8 bits ke 4 hisson) mein divide hoti hain:

$$\text{Octets: } [8 \text{ bits}] . [8 \text{ bits}] . [8 \text{ bits}] . [8 \text{ bits}]$$

CIDR notation `/25` ka matlab hai ke pehli **25 bits** network portion ke liye "ON" (`1`) hain.

---

### Step 2: Binary Representation
25 bits ko sequential `1`s mein fill karein aur baaki 7 bits ko `0`s rakhein:

* **1st Octet (8 bits):** `11111111` $= \mathbf{255}$
* **2nd Octet (8 bits):** `11111111` $= \mathbf{255}$
* **3rd Octet (8 bits):** `11111111` $= \mathbf{255}$
* **4th Octet (8 bits):** `10000000` (1 bit `1` + 7 bits `0`)

---

### Step 3: Decimal Conversion (4th Octet)
8-bit binary positional values yeh hoti hain:
$$[128,\ 64,\ 32,\ 16,\ 8,\ 4,\ 2,\ 1]$$

4th octet binary `10000000` calculation:
$$(1 \times 128) + (0 \times 64) + (0 \times 32) + (0 \times 16) + (0 \times 8) + (0 \times 4) + (0 \times 2) + (0 \times 1) = \mathbf{128}$$

**Full Subnet Mask Decimal Form:** **`255.255.255.128`**

---

## Quick Reference Table (/24 to /30)

| CIDR Prefix | 4th Octet (Binary) | Last Octet (Decimal) | Full Subnet Mask |
| :--- | :--- | :--- | :--- |
| **`/24`** | `00000000` | `0` | `255.255.255.0` |
| **`/25`** | `10000000` | **`128`** | **`255.255.255.128`** |
| **`/26`** | `11000000` | `192` ($128+64$) | `255.255.255.192` |
| **`/27`** | `11100000` | `224` ($128+64+32$) | `255.255.255.224` |
| **`/28`** | `11110000` | `240` ($128+64+32+16$) | `255.255.255.240` |
| **`/29`** | `11111000` | `248` ($128+64+32+16+8$) | `255.255.255.248` |
| **`/30`** | `11111100` | `252` ($128+64+32+16+8+4$) | `255.255.255.252` |
