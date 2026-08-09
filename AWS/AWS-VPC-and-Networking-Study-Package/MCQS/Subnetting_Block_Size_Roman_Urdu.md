# Study Notes: Subnetting Block Size Ki Calculation

## Question / Sawal
**Agar kisi subnet mask ka last octet 224 hai, toh uska Block Size calculate karne ka aasan formula kya hai?**

---

## Correct Answer & Standard Formula

**Sahi Formula:** `256 - Subnet Mask Ka Last Octet`  
**Sahi Calculation:** `256 - 224 = 32`

> **Note (Quiz Screenshot Par):** Screenshot mein `224 / 2 = 112` select hua hai, jo ke **ghalt** hai. Networking mein Block Size nikalne ke liye kabhi bhi 2 se divide nahi kiya jata.

---

## Detailed Step-by-Step Breakdown

### 1. Universal Block Size Formula
IPv4 Subnetting mein kisi bhi subnet mask ka Block Size (jise Increment ya Step Size bhi kehte hain) nikalne ka standard formula yeh hai:

$$\text{Block Size} = 256 - \text{Subnet Mask Ki Value (Interesting Octet)}$$

### 2. Last Octet `224` (`/27`) Ki Calculation
* Subnet Mask: `255.255.255.224` (CIDR `/27`)
* Last Octet Ki Value: **`224`**
* Formula Ka Istemal:
  $$256 - 224 = 32$$

Is ka matlab hai ke **Block Size = 32** hai.

---

## Subnet Ranges Visualization (Block Size = 32)

Jab Block Size 32 hota hai, toh subnets 32 ke gaps (increments) par chalte hain:

| Subnet # | Network ID | Usable IP Range | Broadcast Address |
| :--- | :--- | :--- | :--- |
| **Subnet 1** | `10.0.0.0` | `10.0.0.1` - `10.0.0.30` | `10.0.0.31` |
| **Subnet 2** | `10.0.0.32` | `10.0.0.33` - `10.0.0.62` | `10.0.0.63` |
| **Subnet 3** | `10.0.0.64` | `10.0.0.65` - `10.0.0.94` | `10.0.0.95` |
| **Subnet 4** | `10.0.0.96` | `10.0.0.97` - `10.0.0.126` | `10.0.0.127` |
| **...** | ... | ... | ... |
| **Subnet 8** | `10.0.0.224` | `10.0.0.225` - `10.0.0.254` | `10.0.0.255` |

---

## Options Ka Analysis

* **`256 - 128 = 128`** $\rightarrow$ **Ghalt.** Yeh calculation `/25` subnet (`255.255.255.128`) ke liye hoti hai.
* **`256 - 224 = 32`** $\rightarrow$ **Sahi Jawab.** Sahi formula aur sahi mathematical result.
* **`224 / 2 = 112`** $\rightarrow$ **Ghalt.** Division by 2 subnetting block size ka koi valid formula nahi hai.
* **`32 * 8 = 256`** $\rightarrow$ **Ghalt.** Yeh total IP capacity ko verify karta hai, lekin block size calculate karne ka formula nahi hai.
