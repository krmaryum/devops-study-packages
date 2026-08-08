# Study Notes: Subnetting - Finding Network ID for a Subnet

## Question
**`10.0.0.0/24` ke teesray `/26` subnet ki Network ID kya hogi?**

---

## Correct Answer
**`10.0.0.128`**

---

## Step-by-Step Explanation

### Step 1: Subnet Mask & Block Size Calculate Karein
1. **Subnet Mask:** `/26` prefix ka matlab decimal form mein **`255.255.255.192`** hota hai.
2. **Block Size Formula:**  
   $$	ext{Block Size} = 256 - 	ext{Last Octet Value}$$
   $$	ext{Block Size} = 256 - 192 = 64$$
   > **Result:** Har subnet **64 IPs** ke block par chalega.

---

### Step 2: Subnets Break Down Karein
Block size 64 ke hisab se $0$ se shuru karke $64$ ka izafa (step size) karte jayein:

| Subnet Number | Network ID | IP Address Range | Broadcast Address |
| :--- | :--- | :--- | :--- |
| **1st Subnet** | `10.0.0.0` | `10.0.0.1` – `10.0.0.62` | `10.0.0.63` |
| **2nd Subnet** | `10.0.0.64` | `10.0.0.65` – `10.0.0.126` | `10.0.0.127` |
| **3rd Subnet** | **`10.0.0.128`** | `10.0.0.129` – `10.0.0.190` | `10.0.0.191` |
| **4th Subnet** | `10.0.0.192` | `10.0.0.193` – `10.0.0.254` | `10.0.0.255` |

---

### Conclusion
Chunke teesra subnet `10.0.0.128` se shuru hota hai, is liye **3rd subnet ki Network ID `10.0.0.128` hai**.

---

### Quick Shortcut Formula
$$N	ext{th Subnet Network ID} = (N - 1) 	imes 	ext{Block Size}$$

Teesray ($N = 3$) subnet ke liye:
$$	ext{Network ID} = (3 - 1) 	imes 64 = 2 	imes 64 = 128$$
$$ightarrow 	ext{Network ID} = \mathbf{10.0.0.128}$$
