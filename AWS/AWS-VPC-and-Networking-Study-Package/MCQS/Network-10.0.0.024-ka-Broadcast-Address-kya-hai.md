# Study Notes: Subnetting & Broadcast Addresses

## Question
**Network 10.0.0.0/24 ka Broadcast Address kya hai?**

---

## Answer & Core Explanation
**Correct Answer:** `10.0.0.255`

In a IPv4 network using CIDR notation, the **very last IP address** of any given subnet block is reserved as the **Broadcast Address**. 

---

## Step-by-Step Breakdown

### 1. Understanding `/24` Prefix Length
* A standard IPv4 address consists of 32 bits divided into 4 octets (8 bits each).
* `/24` means the first **24 bits** (first 3 octets: `10.0.0`) are locked for the **Network Portion**.
* The remaining **8 bits** (last octet) are allocated for **Host Addresses**.

### 2. IP Range Calculation
* Total IP addresses in an 8-bit host portion = $2^8 = 256$ addresses.
* Range: `10.0.0.0` to `10.0.0.255`

### 3. Role of Specific Addresses in `10.0.0.0/24`

| IP Address | Role / Function | Usable for Hosts? |
| :--- | :--- | :--- |
| **`10.0.0.0`** | **Network ID** (Identifies the entire subnet) | No |
| **`10.0.0.1`** | First Usable Host IP (Often assigned to Default Gateway) | Yes |
| **`10.0.0.2` - `10.0.0.253`** | Intermediate Usable Host IPs | Yes |
| **`10.0.0.254`** | Last Usable Host IP | Yes |
| **`10.0.0.255`** | **Broadcast Address** (Sends packets to all devices in subnet) | No |

---

## Analysis of Question Options

* **`10.0.0.0`** $ightarrow$ **Incorrect.** This is the Network Address (Network ID).
* **`10.0.0.1`** $ightarrow$ **Incorrect.** This is the first usable host IP address.
* **`10.0.0.255`** $ightarrow$ **Correct.** This is the broadcast address reserved for multi-node communication within the subnet.
* **`10.0.0.254`** $ightarrow$ **Incorrect.** This is the last usable host IP address.
