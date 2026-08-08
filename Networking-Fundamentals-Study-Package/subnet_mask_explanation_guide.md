# Study Notes: What is a Subnet Mask?

A **Subnet Mask** is a 32-bit number that masks (covers) an IP address to divide it into two parts: the **Network ID** and the **Host ID**.

It tells devices and routers which part of an IP address refers to the local network segment and which part refers to the specific device (host) on that network.

---

## 1. How a Subnet Mask Works

A subnet mask consists of a continuous sequence of **`1`s** followed by a continuous sequence of **`0`s** in binary:
* **`1`s (On bits):** Represent the **Network portion**.
* **`0`s (Off bits):** Represent the **Host portion**.

### Binary Breakdown of `255.255.255.0`

```text
Subnet Mask (Decimal): 255.255.255.0
Subnet Mask (Binary):  11111111 . 11111111 . 11111111 . 00000000
                       |---------- 24 Network Bits -----------| |-- 8 Host Bits --|
```

---

## 2. Practical Example: `192.168.1.50 / 255.255.255.0`

When a host applies the subnet mask `255.255.255.0` to the IP address `192.168.1.50`, a bitwise AND operation determines the network segment:

| Component | Decimal Value | Binary Representation | Description |
| :--- | :--- | :--- | :--- |
| **IP Address** | `192.168.1.50` | `11000000.10101000.00000001.00110010` | Unique IP assigned to device |
| **Subnet Mask** | `255.255.255.0` | `11111111.11111111.11111111.00000000` | Defines network/host split |
| **Network ID** | `192.168.1.0` | `11000000.10101000.00000001.00000000` | Address representing network |
| **Host Portion** | `.50` | `00000000.00000000.00000000.00110010` | Specific host address within subnet |

---

## 3. Key Roles of a Subnet Mask

1. **Determines Local vs. Remote Traffic Routing:**
   * When Device A sends data to Device B, Device A applies its own subnet mask to Device B's IP address.
   * **If Network IDs match:** Device B is on the **same local network**. Traffic is sent directly via Switch/ARP.
   * **If Network IDs differ:** Device B is on a **remote network**. Traffic is forwarded to the **Default Gateway (Router)**.

2. **Defines Subnet Capacity:**
   * The number of host bits (`0`s) determines how many total and usable host addresses exist in the network:
     $$	ext{Total IPs} = 2^{	ext{Host Bits}}$$
     $$	ext{Usable Hosts} = 2^{	ext{Host Bits}} - 2$$

---

## 4. Subnet Mask & CIDR Conversion Cheat Sheet

In CIDR notation, the subnet mask is expressed by a slash (`/`) followed by the total count of network bits (`1`s).

| Subnet Mask | Binary Representation | CIDR Notation | Host Bits ($H$) | Usable Hosts ($2^H - 2$) |
| :--- | :--- | :--- | :--- | :--- |
| `255.0.0.0` | `11111111.00000000.00000000.00000000` | `/8` | 24 | 16,777,214 |
| `255.255.0.0` | `11111111.11111111.00000000.00000000` | `/16` | 16 | 65,534 |
| `255.255.255.0` | `11111111.11111111.11111111.00000000` | `/24` | 8 | 254 |
| `255.255.255.128` | `11111111.11111111.11111111.10000000` | `/25` | 7 | 126 |
| `255.255.255.192` | `11111111.11111111.11111111.11000000` | `/26` | 6 | 62 |
| `255.255.255.224` | `11111111.11111111.11111111.11100000` | `/27` | 5 | 30 |
| `255.255.255.240` | `11111111.11111111.11111111.11110000` | `/28` | 4 | 14 |
| `255.255.255.248` | `11111111.11111111.11111111.11111000` | `/29` | 3 | 6 |
| `255.255.255.252` | `11111111.11111111.11111111.11111100` | `/30` | 2 | 2 (Point-to-Point) |
