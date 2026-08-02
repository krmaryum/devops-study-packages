# Networking Fundamentals — Roman Urdu Study Notes

## Learning objectives

Is module ke baad aap:

- samajh saken ge ke devices local aur remote network par kaise communicate karti hain;
- OSI aur TCP/IP models compare kar saken ge;
- switch, router, gateway, firewall aur access point ka role bata saken ge;
- MAC, IPv4, IPv6, CIDR aur basic subnetting samajh saken ge;
- TCP aur UDP ka farq aur common ports identify kar saken ge;
- DNS, DHCP, ARP, ICMP, NAT, VLAN aur routing explain kar saken ge;
- Linux par network inspect aur troubleshoot kar saken ge.

## 1. Networking kya hai?

Computer network devices ka group hota hai jo wired ya wireless connection ke zariye data exchange karta hai. Communication ke liye har device ko sahi address, destination tak path aur compatible protocol chahiye.

Networking se hum:

- websites aur applications access karte hain;
- files aur printers share karte hain;
- SSH se remote administration karte hain;
- email, voice aur video use karte hain;
- cloud services, monitoring, backups aur automation chalate hain.

Basic data flow:

```text
Application data
    ↓
TCP segment ya UDP datagram
    ↓
IP packet
    ↓
Ethernet/Wi-Fi frame
    ↓
Cable, fiber ya radio par physical signal
```

## 2. Important terms

| Term | Asaan meaning |
|---|---|
| Host | Network se connected device |
| Client | Service request karta hai |
| Server | Service provide karta hai |
| Interface | Physical ya virtual network connection |
| NIC | Network Interface Card/Controller |
| Protocol | Communication ke agreed rules |
| Packet | Network layer ka data unit |
| Frame | Data-link layer ka data unit |
| Port | Application ka logical endpoint |
| Bandwidth | Link ki maximum theoretical capacity |
| Throughput | Asal mein successfully transfer hone wala data |
| Latency | Data bhejne aur milne ka delay |
| Jitter | Delay mein variation |
| Packet loss | Destination tak na pohanchne wale packets |

## 3. Network types

| Type | Scope |
|---|---|
| PAN | Personal devices ka chhota area |
| LAN | Home, office, classroom ya data center |
| WLAN | Wi-Fi wala LAN |
| CAN | Campus ya nearby buildings |
| MAN | City level network |
| WAN | Bara geographical area; Internet sab se bara example |
| VPN | Doosre network ke upar encrypted logical network |

## 4. OSI model

OSI seven-layer reference model hai. Is se networking functions samajhna aur problems troubleshoot karna asaan hota hai.

| Layer | Naam | Kaam | Examples |
|---:|---|---|---|
| 7 | Application | User applications ko network services | HTTP, HTTPS, DNS, SSH |
| 6 | Presentation | Format, encoding, encryption | TLS, JSON, UTF-8 |
| 5 | Session | Sessions establish aur manage | Session control |
| 4 | Transport | End-to-end delivery aur ports | TCP, UDP |
| 3 | Network | IP addressing aur routing | IPv4, IPv6, ICMP, router |
| 2 | Data Link | Frames, MAC, local delivery | Ethernet, Wi-Fi, VLAN, switch |
| 1 | Physical | Signals aur media | Cable, fiber, radio |

Layer 7 se 1 tak yaad rakhne ka jumla:

```text
All People Seem To Need Data Processing
```

Encapsulation:

```text
Data → Segment/Datagram → Packet → Frame → Bits
```

Sender par headers add hote hain. Receiver par decapsulation ke through headers remove hote hain.

## 5. TCP/IP model

| TCP/IP layer | OSI layers | Examples |
|---|---|---|
| Application | 7, 6, 5 | HTTP, DNS, SSH, DHCP |
| Transport | 4 | TCP, UDP |
| Internet | 3 | IP, ICMP |
| Network Access | 2, 1 | Ethernet, Wi-Fi, ARP |

OSI learning aur troubleshooting ke liye bohat useful hai. TCP/IP practical Internet protocol suite ko represent karta hai.

## 6. Network devices

| Device | Kaam |
|---|---|
| Hub | Bits ko sab ports par repeat karta hai; ab aam tor par obsolete hai |
| Switch | MAC table dekh kar Ethernet frames forward karta hai |
| Router | Routing table dekh kar IP packets networks ke darmiyan bhejta hai |
| Default gateway | Local subnet se bahar traffic bhejne wala router |
| Firewall | Policy ke mutabiq traffic allow ya block karta hai |
| Access point | Wireless clients ko network se connect karta hai |
| Load balancer | Connections multiple servers mein distribute karta hai |
| Proxy | Client ya server ki taraf se request intermediate karta hai |
| IDS/IPS | Suspicious activity detect ya prevent karta hai |

Simple rule:

```text
Switch → Layer 2 → MAC address
Router → Layer 3 → IP address aur route
```

## 7. MAC address aur ARP

MAC address data-link layer par network interface ko identify karta hai:

```text
00:1a:2b:3c:4d:5e
```

Switch source MAC addresses se seekhta hai ke kaunsa device kis port par hai.

ARP local network par IPv4 address ko MAC address se map karta hai:

```text
Who has 192.168.1.1?
192.168.1.1 apna MAC address reply karta hai.
```

Linux command:

```bash
ip neigh show
```

IPv6 mein ARP ki jagah ICMPv6-based Neighbor Discovery Protocol use hota hai.

## 8. IPv4 addressing

IPv4 address 32 bits ka hota hai:

```text
192.168.10.25
```

Interface ko aam tor par chahiye:

- IP address;
- prefix/subnet mask;
- remote networks ke liye default gateway;
- name resolution ke liye DNS servers.

Private ranges:

| Range | CIDR |
|---|---|
| `10.0.0.0`–`10.255.255.255` | `10.0.0.0/8` |
| `172.16.0.0`–`172.31.255.255` | `172.16.0.0/12` |
| `192.168.0.0`–`192.168.255.255` | `192.168.0.0/16` |

Special addresses:

- `127.0.0.1` — loopback;
- `169.254.0.0/16` — link-local/APIPA;
- `0.0.0.0/0` — default route;
- `255.255.255.255` — limited broadcast.

## 9. CIDR aur subnetting

```text
192.168.10.25/24
```

`/24` ka matlab 24 network bits aur 8 host bits. Mask `255.255.255.0` hai.

| Prefix | Mask | Total addresses | Traditional usable hosts |
|---:|---|---:|---:|
| `/24` | `255.255.255.0` | 256 | 254 |
| `/25` | `255.255.255.128` | 128 | 126 |
| `/26` | `255.255.255.192` | 64 | 62 |
| `/27` | `255.255.255.224` | 32 | 30 |
| `/28` | `255.255.255.240` | 16 | 14 |
| `/29` | `255.255.255.248` | 8 | 6 |
| `/30` | `255.255.255.252` | 4 | 2 |

Example `192.168.10.77/26`:

- block size 64;
- subnet starts `.0`, `.64`, `.128`, `.192`;
- network `192.168.10.64`;
- usable range `192.168.10.65` se `192.168.10.126`;
- broadcast `192.168.10.127`.

Formula:

```text
Host bits = 32 − prefix
Total addresses = 2^(host bits)
Traditional usable = total − 2
```

## 10. IPv6 basics

IPv6 128-bit addressing use karta hai:

```text
2001:db8:1234:1::25/64
```

Important ranges:

- `::1/128` — loopback;
- `fe80::/10` — link-local;
- `2000::/3` — global unicast;
- `fc00::/7` — unique local;
- `::/0` — default route.

Continuous zero groups ko ek dafa `::` se shorten kiya ja sakta hai. IPv6 broadcast use nahi karta; multicast aur anycast use ho sakte hain.

## 11. TCP aur UDP

| TCP | UDP |
|---|---|
| Connection-oriented | Connectionless |
| Reliable aur ordered byte stream | Best-effort datagrams |
| Acknowledgement aur retransmission | Delivery guarantee nahi |
| Flow aur congestion control | Kam overhead |
| HTTPS, SSH, email | DNS queries, streaming, real-time traffic |

TCP handshake:

```text
Client → SYN
Server → SYN-ACK
Client → ACK
```

Port number application service ka logical endpoint hota hai.

## 12. Common ports

| Protocol | Port | Transport | Kaam |
|---|---:|---|---|
| SSH | 22 | TCP | Secure remote administration |
| DNS | 53 | UDP/TCP | Name resolution |
| DHCPv4 | 67/68 | UDP | Dynamic IPv4 configuration |
| HTTP | 80 | TCP | Web |
| HTTPS | 443 | TCP | Encrypted web |
| NTP | 123 | UDP | Time synchronization |
| SMTP | 25 | TCP | Mail transfer |
| IMAP | 143 | TCP | Mailbox access |
| IMAPS | 993 | TCP | Encrypted IMAP |
| LDAP | 389 | TCP/UDP | Directory service |
| LDAPS | 636 | TCP | LDAP over TLS |
| SMB | 445 | TCP | File sharing |
| RDP | 3389 | TCP/UDP | Remote desktop |

Port sirf convention hai. Service nonstandard port par bhi chal sakti hai.

## 13. DHCP

DHCP automatically IP, prefix, gateway, DNS aur lease duration provide karta hai.

DORA process:

```text
Discover → Offer → Request → Acknowledge
```

Commands:

```bash
ip address show
nmcli device show
journalctl -u NetworkManager
```

## 14. DNS

DNS names ko IP addresses mein resolve karta hai.

| Record | Kaam |
|---|---|
| A | Name se IPv4 |
| AAAA | Name se IPv6 |
| CNAME | Alias |
| MX | Mail server |
| NS | Authoritative name server |
| PTR | Reverse lookup |
| TXT | Verification aur policy text |

Commands:

```bash
dig example.com
dig +short example.com
dig @1.1.1.1 example.com
dig -x 192.0.2.10
getent hosts example.com
resolvectl status
```

`/etc/hosts` local static mappings rakhta hai. `/etc/nsswitch.conf` lookup order control karta hai. `/etc/resolv.conf` resolver configuration dikhata hai, lekin system service is file ko generate kar sakti hai.

## 15. Routing aur default gateway

Router routing table dekh kar packet ka path select karta hai.

```bash
ip route show
ip route get 8.8.8.8
ip -6 route show
```

Example:

```text
default via 192.168.10.1 dev eth0
192.168.10.0/24 dev eth0 proto kernel src 192.168.10.25
```

Sab se specific matching route win karta hai. Agar specific route na mile to default route use hota hai.

## 16. NAT

NAT traffic cross hote waqt address information change karta hai.

- Source NAT source address change karta hai, aksar outbound Internet access ke liye.
- Destination NAT destination address change karta hai, aksar port forwarding ke liye.
- PAT ports translate karke multiple private hosts ko ek public IPv4 share karwata hai.

NAT firewall ka replacement nahi hai.

## 17. VLAN

VLAN logical Layer 2 broadcast domain banati hai.

- Access port aam tor par ek endpoint ke liye ek VLAN carry karta hai.
- Trunk multiple tagged VLANs carry kar sakta hai.
- VLANs ke darmiyan communication ke liye routing aur security policy chahiye.

Linux VLAN interface `eth0.20` jaisa dikh sakta hai.

## 18. Important Linux commands

Interfaces aur addresses:

```bash
ip -brief address
ip link show
ip -s link show
nmcli device status
```

Routes aur neighbors:

```bash
ip route show
ip route get 1.1.1.1
ip neigh show
```

Listening ports:

```bash
ss -tulpen
ss -lntp
ss -s
```

Connectivity:

```bash
ping -c 4 127.0.0.1
ping -c 4 GATEWAY_IP
ping -c 4 1.1.1.1
tracepath example.com
```

DNS aur application:

```bash
dig example.com
getent hosts example.com
curl -I https://example.com
nc -vz example.com 443
```

Packet capture:

```bash
sudo tcpdump -ni any
sudo tcpdump -ni eth0 port 53
```

Sirf authorized traffic capture karein. Packet capture mein credentials, tokens ya confidential data ho sakta hai.

## 19. NetworkManager static configuration example

```bash
nmcli device status
nmcli connection show

sudo nmcli connection add type ethernet ifname eth0 con-name static-eth0 \
  ipv4.method manual \
  ipv4.addresses 192.168.10.25/24 \
  ipv4.gateway 192.168.10.1 \
  ipv4.dns "192.168.10.10 1.1.1.1"

sudo nmcli connection up static-eth0
```

Apne lab ke sahi values use karein. Remote system par ghalat change SSH session disconnect kar sakta hai.

## 20. Troubleshooting workflow

1. Problem ka symptom, scope aur recent change confirm karein.
2. Cable/Wi-Fi aur interface link state check karein.
3. IP address aur prefix verify karein.
4. Local neighbor ke liye ARP/NDP check karein.
5. Routing table aur selected route check karein.
6. Loopback, local IP, gateway, remote IP aur phir hostname test karein.
7. IP connectivity aur DNS ko separately test karein.
8. Confirm karein service expected address aur port par listen kar rahi hai.
9. Firewall, security group, ACL, NAT, proxy aur load balancer check karein.
10. Logs dekhein aur authorization ho to packet capture karein.
11. Ek controlled change karein, result verify aur document karein.

| Result | Kahan check karein |
|---|---|
| Loopback fail | Local TCP/IP stack ya system |
| Gateway fail | Interface, subnet, VLAN, ARP, switch ya gateway |
| Remote IP works, name fails | DNS |
| Ping works, app fails | Port, listener, firewall, TLS ya application |
| Local listener works, remote fails | Firewall, route, NAT, ACL ya bind address |

## 21. Security basics

- least-privilege firewall rules use karein;
- sirf required services expose karein;
- plaintext ki jagah SSH aur TLS use karein;
- VLANs/subnets se segmentation karein;
- management network protect karein;
- unused listeners remove aur services patch karein;
- remote access par authentication aur authorization lagayen;
- logs aur configuration changes monitor karein;
- permission ke baghair scan ya packet capture na karein.

## 22. Mini lab

### Local configuration record karein

```bash
ip -brief address
ip link show
ip route show
ip neigh show
resolvectl status 2>/dev/null || cat /etc/resolv.conf
```

Active interface, IP/prefix, gateway, DNS aur local subnet identify karein.

### Path stages mein test karein

```bash
ping -c 3 127.0.0.1
ping -c 3 YOUR_GATEWAY
ping -c 3 1.1.1.1
getent hosts example.com
curl -I https://example.com
```

`YOUR_GATEWAY` ki jagah `ip route` mein dikhne wala gateway likhein.

### Local sockets inspect karein

```bash
ss -tulpen
ss -s
```

Ek listener ka protocol, address, port aur process identify karein.

### DNS traffic observe karein

Terminal 1:

```bash
sudo tcpdump -ni any port 53
```

Terminal 2:

```bash
dig example.com
```

`Ctrl+C` se capture stop karein.

## Interview quick review

1. Switch MAC se frames forward karta hai; router IP routes se packets forward karta hai.
2. Default gateway local subnet se bahar traffic bhejta hai.
3. ARP local IPv4 ko MAC se map karta hai.
4. TCP reliable ordered stream hai; UDP best-effort datagram hai.
5. DNS names resolve karta hai; DHCP configuration assign karta hai.
6. `/24` mein 256 total aur traditionally 254 usable IPv4 addresses hoti hain.
7. NAT addresses translate karta hai; firewall traffic policy enforce karta hai.
8. VLANs Layer 2 broadcast domains separate karti hain.
9. `ip`, `ss`, `dig`, `ping`, `tracepath`, `curl` aur `tcpdump` important Linux tools hain.
10. Troubleshooting order: link → address → route → DNS → port → application.

## Final summary

```text
Name → DNS → IP
Local destination → ARP/NDP → switch → host
Remote destination → gateway → routers → destination
Application → TCP/UDP port → service
Troubleshooting → link → address → route → DNS → port → app
```

