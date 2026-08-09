# Study Notes: Subnetting Aur Broadcast Addresses

## Question
**Network 10.0.0.0/24 ka Broadcast Address kya hai?**

---

## Answer & Core Explanation
**Sahi Jawab:** `10.0.0.255`

IPv4 network mein CIDR notation ke mutabiq, kisi bhi subnet block ka **sab se aakhri IP address** hamesha **Broadcast Address** ke taur par reserve hota hai.

---

## Step-by-Step Breakdown

### 1. `/24` Prefix Length Ko Samajhna
* Ek standard IPv4 address mein 32 bits hote hain jo 4 octets (har octet mein 8 bits) mein divided hote hain.
* `/24` ka matlab hai ke pehli **24 bits** (pehlay 3 octets: `10.0.0`) **Network Portion** ke liye locked hain.
* Baqi bachi hui **8 bits** (aakhri octet) **Host Addresses** ke liye assign hoti hain.

### 2. IP Range Ki Calculation
* 8-bit host portion mein total IP addresses = $2^8 = 256$ addresses.
* IP Range: `10.0.0.0` se `10.0.0.255` tak.

### 3. `10.0.0.0/24` Mein Specific Addresses Ka Kirdar

| IP Address | Role / Function | Hosts Ke Liye Usable Hai? |
| :--- | :--- | :--- |
| **`10.0.0.0`** | **Network ID** (Poore subnet ko represent karta hai) | Nahi |
| **`10.0.0.1`** | Pehla Usable Host IP (Aam taur par Default Gateway ko dia jata hai) | Haan |
| **`10.0.0.2` - `10.0.0.253`** | Darmiyani Usable Host IPs | Haan |
| **`10.0.0.254`** | Aakhri Usable Host IP | Haan |
| **`10.0.0.255`** | **Broadcast Address** (Subnet ke tamam devices ko ek sath packets bhejne ke liye) | Nahi |

---

## Question Options Ka Analysis

* **`10.0.0.0`** $ightarrow$ **Ghalt.** Yeh Network Address (Network ID) hai.
* **`10.0.0.1`** $ightarrow$ **Ghalt.** Yeh pehla usable host IP address hai.
* **`10.0.0.255`** $ightarrow$ **Sahi.** Yeh broadcast address hai jo subnet ke andar multi-node communication ke liye reserve hota hai.
* **`10.0.0.254`** $ightarrow$ **Ghalt.** Yeh aakhri usable host IP address hai.
