# Study Notes: Point-to-Point WAN Link Subnetting

## Question
**Point-to-Point WAN link (do routers ke darmiyan) ke liye konsa prefix sab se efficient aur standard mana jata hai?**

---

## Correct Answer
**`/30`**

---

## Detailed Explanation

### 1. Requirements & IP Calculation
* **Point-to-Point Link Requirement:** Jab do routers ko aapas mein direct connect kiya jata hai, toh hamein sirf **2 IP addresses** ki zaroorat hoti hai (ek Router A ke interface ke liye aur ek Router B ke interface ke liye).
* **Formula:** Usable IPs = $2^{H} - 2$ (jahan $H$ bachi hui host bits hain).

---

### 2. Prefix Breakdown Comparison

#### **`/30` Prefix (Sahi Jawab):**
* **Total Bits:** 32
* **Host Bits ($H$):** $32 - 30 = 2$ bits
* **Total IP Addresses:** $2^2 = 4$
* **Usable IP Addresses:** $4 - 2 = 2$ IPs

**IP Role Breakdown:**
1. **1st IP:** Network ID
2. **2nd IP:** Router A Interface
3. **3rd IP:** Router B Interface
4. **4th IP:** Broadcast Address

> **Result:** Is mein ek bhi IP address waste nahi hota. Puray subnet mein zaroorat ke mutabiq exact 2 IPs usable hain.

---

### Doosray Options Kyun Ghalat Hain?

* **`/24`:** Is mein **254 usable IPs** hote hain. Agar do routers ke link ke liye `/24` use karein, toh **252 IP addresses waste** ho jayenge.
* **`/16`:** Is mein **65,534 usable IPs** hote hain, jo do routers ke link ke liye bohot barra wastage hai.
* **`/28`:** Is mein **14 usable IPs** hote hain, jo ke 2 routers ke link ke hisab se **12 extra IPs waste** karta hai.

---

### Extra Tip / Advanced Note
*(Note: Modern networking standards mein **RFC 3021** ke tehat `/31` prefix bhi point-to-point links par istemal hota hai jismein broadcast/network ID ka rule bypass karke exact 2 IPs use hote hain, lekin traditional networking aur CCNA/networking certifications mein **`/30`** hi standard answer mana jata hai).*
