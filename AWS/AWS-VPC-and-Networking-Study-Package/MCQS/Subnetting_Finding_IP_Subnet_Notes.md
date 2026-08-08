# Study Notes: Subnetting - Identifying the Subnet for a Specific IP

## Question
**IP address `10.0.0.65/26` kis subnet ka hissa hai?**

---

## Correct Answer
**`10.0.0.64/26`**

---

## Step-by-Step Explanation

### Step 1: Subnet Mask & Block Size Calculate Karein
1. **Subnet Mask:** `/26` prefix ka subnet mask decimal form mein **`255.255.255.192`** hota hai.
2. **Block Size Formula:**  
   $$\text{Block Size} = 256 - \text{Last Octet Value}$$
   $$\text{Block Size} = 256 - 192 = 64$$
   > **Result:** Har subnet **64 IPs** ke block size (step size) par chalega.

---

### Step 2: Subnets Break Down & Ranges

Block size 64 ke hisab se zero se start karke subnets ki ranges banayein:

| Subnet Number | Network ID | Usable Host IP Range | Broadcast Address |
| :--- | :--- | :--- | :--- |
| **1st Subnet** | `10.0.0.0/26` | `10.0.0.1` – `10.0.0.62` | `10.0.0.63` |
| **2nd Subnet** | **`10.0.0.64/26`** | **`10.0.0.65` – `10.0.0.126`** | `10.0.0.127` |
| **3rd Subnet** | `10.0.0.128/26` | `10.0.0.129` – `10.0.0.190` | `10.0.0.191` |
| **4th Subnet** | `10.0.0.192/26` | `10.0.0.193` – `10.0.0.254` | `10.0.0.255` |

---

### Conclusion
IP address `10.0.0.65` doosray subnet (`10.0.0.64` se `10.0.0.127`) ke andar aati hai aur yeh is subnet ka **sab se pehla usable host IP** (`First Usable Host`) hai.

Is liye is IP ka parent subnet **`10.0.0.64/26`** hai.

---

### Quick Shortcut Method for Exams
1. Given IP ka target octet dekhein: `.65`
2. Block size: `64`
3. Target octet ko block size se divide karke floor value lein:  
   $$65 \div 64 = 1.015 \rightarrow 1$$
4. Network ID ka last octet = $1 \times 64 = 64$  
   $$\rightarrow \mathbf{10.0.0.64/26}$$
