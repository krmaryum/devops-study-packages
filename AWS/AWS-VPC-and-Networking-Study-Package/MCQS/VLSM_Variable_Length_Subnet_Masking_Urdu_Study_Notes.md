# Study Notes: Variable Length Subnet Masking (VLSM)

## Question / Sawal
**Variable Length Subnet Masking (VLSM) ka kya fayda hota hai?**

---

## Correct Answer

**Sahi Jawab:** IP addresses ki wastage kam hoti hai aur mukhtalif sizes ke subnets banaye ja sakte hain.

> **Note (Quiz Screenshot Par):** Screenshot mein *"Yeh sirf IPv6 ke saath kaam karta hai"* select hua hai, jo ke **ghalt** hai. VLSM khas tor par IPv4 addresses ki wastage rokne ke liye istemal hota hai.

---

## Detailed Explanation

### 1. VLSM (Variable Length Subnet Masking) Kya Hai?
Standard Subnetting (jise FLSM - Fixed Length Subnet Masking kehte hain) mein poore network ko barabar sizes ke subnets mein break kiya jata hai. 

Iske muqable mein, **VLSM** ek aisi skill (technique) hai jo aapko ek hi network block ko **mukhtalif sizes (different CIDR prefixes / subnet masks)** ke subnets mein divide karne ki ijazat deti hai—zarurat ke mutabiq.

### 2. Practical Example (Wastage Kaise Kam Hoti Hai?)
Farz karein aapke paas ek **`10.0.0.0/24`** block hai (Total 256 IP addresses):

* **Sales Department (50 Hosts):** Isko `/26` subnet (64 IPs) assign kiya.
* **IT Department (20 Hosts):** Isko `/27` subnet (32 IPs) assign kiya.
* **Router-to-Router Link (2 Hosts):** Isko `/30` subnet (4 IPs) assign kiya.

**FLSM vs VLSM Difference:**
* **FLSM Ke Saath:** Router link ke 2 IPs ke liye bhi 64 IPs ka subnet dena parta, jisse 60 IPs zaya ho jaate.
* **VLSM Ke Saath:** Sirf 4 IPs ka subnet de kar 60 IPs bacha liye gaye.

---

## Options Ka Analysis

* **Option 1: IP addresses ki wastage kam hoti hai aur mukhtalif sizes ke subnets banaye ja sakte hain**  
  $
ightarrow$ **Sahi Jawab.** Yeh VLSM ka asli aur sab se bara maqsad hai.

* **Option 2: Yeh bilkul bhi routers ka istemal nahi hone deta**  
  $
ightarrow$ **Ghalt.** VLSM routing protocols (jaise OSPF, EIGRP, RIPv2) ke sath hi kaam karta hai.

* **Option 3: Yeh sirf IPv6 ke saath kaam karta hai**  
  $
ightarrow$ **Ghalt.** VLSM mukhya roop se IPv4 ke limited address space ki wastage rokne ke liye design kiya gaya tha.

* **Option 4: Is se IP addresses ki speed fast ho jaati hai**  
  $
ightarrow$ **Ghalt.** VLSM IP addressing aur subnet allocation ke liye hota hai, speed badhane ke liye nahi.
