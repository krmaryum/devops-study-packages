# Networking Fundamentals — Study Notes

## Learning objectives

After completing this module, you should be able to:

- explain how devices communicate across local and remote networks;
- compare the OSI and TCP/IP models;
- identify switches, routers, gateways, firewalls, access points, and common services;
- understand MAC addresses, IPv4, IPv6, CIDR notation, and basic subnetting;
- compare TCP and UDP and recognize common ports and protocols;
- explain ARP, ICMP, DNS, DHCP, NAT, VLANs, routing, and default gateways;
- inspect and troubleshoot networking on Linux;
- follow a safe, layer-by-layer troubleshooting workflow.

## 1. What is computer networking?

A computer network is a group of devices that exchange data through wired or wireless connections. Each device must have suitable addressing, a path to the destination, and compatible protocols.

Networking supports:

- web browsing and application access;
- file and printer sharing;
- remote administration through SSH;
- email, voice, and video communication;
- cloud services and distributed applications;
- monitoring, backups, automation, and centralized authentication.

### Basic communication flow

```text
Application data
    ↓
TCP or UDP segment/datagram
    ↓
IP packet
    ↓
Ethernet or Wi-Fi frame
    ↓
Physical signal across cable, fiber, or radio
```

The receiving system reverses this process and delivers the data to the correct application.

## 2. Important networking terms

| Term | Meaning |
|---|---|
| Host | A device connected to a network |
| Client | Requests a service |
| Server | Provides a service |
| Node | Any participating network device |
| Interface | A physical or virtual network connection |
| NIC | Network Interface Card/Controller |
| Protocol | Agreed rules for communication |
| Packet | Network-layer unit of data |
| Frame | Data-link-layer unit of data |
| Port | Logical transport endpoint used by an application |
| Bandwidth | Maximum theoretical capacity of a link |
| Throughput | Data successfully transferred per unit of time |
| Latency | Delay between sending and receiving |
| Jitter | Variation in packet delay |
| Packet loss | Packets that fail to reach the destination |

## 3. Network types and scopes

| Type | Typical scope |
|---|---|
| PAN | Personal devices over a very short range |
| LAN | Home, office, classroom, or data-center segment |
| WLAN | LAN using Wi-Fi |
| CAN | Campus or group of nearby buildings |
| MAN | Metropolitan area |
| WAN | Large geographical area; the Internet is the largest example |
| VPN | Encrypted logical network across another network |

## 4. OSI model

The OSI model is a seven-layer reference model used to describe networking functions and troubleshoot problems.

| Layer | Name | Main responsibility | Examples |
|---:|---|---|---|
| 7 | Application | Services used by applications | HTTP, HTTPS, DNS, SSH, SMTP |
| 6 | Presentation | Data format, encoding, encryption | TLS, JSON, UTF-8 |
| 5 | Session | Establishes and manages sessions | Session control, RPC concepts |
| 4 | Transport | End-to-end delivery and ports | TCP, UDP |
| 3 | Network | Logical addressing and routing | IPv4, IPv6, ICMP, routers |
| 2 | Data Link | Frames, MAC addressing, local delivery | Ethernet, Wi-Fi, VLANs, switches |
| 1 | Physical | Signals, media, connectors, bit transmission | Copper, fiber, radio |

Memory aid from Layer 7 to Layer 1:

```text
All People Seem To Need Data Processing
```

### Encapsulation

As data moves down the stack, headers are added. At the destination, headers are removed through decapsulation.

```text
Data → Segment/Datagram → Packet → Frame → Bits
```

## 5. TCP/IP model

The TCP/IP model is the practical model used by Internet protocols.

| TCP/IP layer | Related OSI layers | Examples |
|---|---|---|
| Application | 7, 6, 5 | HTTP, DNS, SSH, DHCP |
| Transport | 4 | TCP, UDP |
| Internet | 3 | IP, ICMP |
| Network Access | 2, 1 | Ethernet, Wi-Fi, ARP, physical media |

The OSI model is excellent for learning and troubleshooting. The TCP/IP model more closely represents the Internet protocol suite.

## 6. Network devices and their roles

| Device | Main role |
|---|---|
| Hub | Repeats incoming bits to all ports; largely obsolete |
| Switch | Forwards Ethernet frames using a MAC address table |
| Router | Forwards IP packets between networks using a routing table |
| Default gateway | Router used when a destination is outside the local subnet |
| Firewall | Permits or blocks traffic according to policy |
| Wireless access point | Connects wireless clients to a network |
| Modem/ONT | Connects customer equipment to an ISP medium |
| Load balancer | Distributes client connections across service instances |
| Proxy | Intermediates requests on behalf of clients or servers |
| IDS/IPS | Detects or prevents suspicious network activity |

Switches mainly make Layer 2 forwarding decisions. Routers mainly make Layer 3 forwarding decisions. Modern devices may combine several roles.

## 7. MAC addresses and local delivery

A MAC address identifies a network interface at the data-link layer. A common Ethernet MAC address is 48 bits and is displayed in hexadecimal:

```text
00:1a:2b:3c:4d:5e
```

A switch learns which source MAC address appears on each port. It then uses its MAC address table to forward frames toward the correct destination port.

### ARP

ARP resolves an IPv4 address to a MAC address on the local network.

```text
Who has 192.168.1.1?
192.168.1.1 replies with its MAC address.
```

Linux neighbor table:

```bash
ip neigh show
```

IPv6 uses Neighbor Discovery Protocol (NDP), which is based on ICMPv6 rather than ARP.

## 8. IPv4 addressing

An IPv4 address contains 32 bits and is written as four decimal octets:

```text
192.168.10.25
```

An interface normally needs:

- an IP address;
- a prefix length or subnet mask;
- a default gateway for remote networks;
- DNS server addresses for name resolution.

### Private IPv4 ranges

| Range | CIDR block |
|---|---|
| `10.0.0.0`–`10.255.255.255` | `10.0.0.0/8` |
| `172.16.0.0`–`172.31.255.255` | `172.16.0.0/12` |
| `192.168.0.0`–`192.168.255.255` | `192.168.0.0/16` |

Other useful IPv4 addresses:

- `127.0.0.1` — loopback;
- `169.254.0.0/16` — IPv4 link-local/APIPA range;
- `0.0.0.0` — unspecified address; in routes, `0.0.0.0/0` means the default route;
- `255.255.255.255` — limited broadcast.

## 9. CIDR and subnetting basics

CIDR notation identifies how many leading bits belong to the network prefix.

```text
192.168.10.25/24
```

`/24` means 24 network bits and 8 host bits. Its subnet mask is `255.255.255.0`.

### Common IPv4 prefixes

| Prefix | Subnet mask | Total addresses | Common usable-host count* |
|---:|---|---:|---:|
| `/24` | `255.255.255.0` | 256 | 254 |
| `/25` | `255.255.255.128` | 128 | 126 |
| `/26` | `255.255.255.192` | 64 | 62 |
| `/27` | `255.255.255.224` | 32 | 30 |
| `/28` | `255.255.255.240` | 16 | 14 |
| `/29` | `255.255.255.248` | 8 | 6 |
| `/30` | `255.255.255.252` | 4 | 2 |

\*Traditional subnet calculation reserves the network and broadcast addresses. `/31` has special point-to-point use, and `/32` represents one IPv4 address.

### Subnet example

For `192.168.10.77/26`:

- block size: 64 addresses;
- subnets begin at `.0`, `.64`, `.128`, and `.192`;
- network address: `192.168.10.64`;
- traditional usable range: `192.168.10.65`–`192.168.10.126`;
- broadcast address: `192.168.10.127`.

Host calculation for ordinary prefixes:

```text
Host bits = 32 − prefix length
Total addresses = 2^(host bits)
Traditional usable hosts = total addresses − 2
```

## 10. IPv6 fundamentals

IPv6 uses 128-bit addresses written in hexadecimal:

```text
2001:db8:1234:1::25/64
```

Important IPv6 ranges:

- `::1/128` — loopback;
- `fe80::/10` — link-local;
- `2000::/3` — global unicast space;
- `fc00::/7` — unique local addresses;
- `::/0` — default route.

IPv6 can shorten one continuous series of zero groups with `::`, but `::` can appear only once in an address. IPv6 has no broadcast; it uses multicast and anycast where appropriate.

## 11. TCP and UDP

| TCP | UDP |
|---|---|
| Connection-oriented | Connectionless |
| Reliable ordered byte stream | Best-effort datagrams |
| Uses acknowledgements and retransmissions | No transport-level delivery guarantee |
| Includes flow and congestion control | Lower overhead |
| Common for HTTPS, SSH, and email | Common for DNS queries, streaming, and real-time traffic |

### TCP three-way handshake

```text
Client → SYN
Server → SYN-ACK
Client → ACK
```

A port number identifies a service endpoint at the transport layer. The combination of protocol, IP address, and port identifies a socket endpoint.

## 12. Common protocols and ports

| Protocol | Port(s) | Transport | Purpose |
|---|---:|---|---|
| SSH | 22 | TCP | Secure remote administration |
| DNS | 53 | UDP/TCP | Name resolution and zone operations |
| DHCPv4 | 67/68 | UDP | Dynamic IPv4 configuration |
| HTTP | 80 | TCP | Web traffic |
| HTTPS | 443 | TCP | Encrypted web traffic |
| NTP | 123 | UDP | Time synchronization |
| SMTP | 25 | TCP | Mail transfer |
| IMAP | 143 | TCP | Mailbox access |
| IMAPS | 993 | TCP | Encrypted IMAP |
| LDAP | 389 | TCP/UDP | Directory services |
| LDAPS | 636 | TCP | LDAP over TLS |
| SMB | 445 | TCP | Windows-style file sharing |
| RDP | 3389 | TCP/UDP | Remote desktop |

Ports are conventions, not proof of application identity. Services can listen on nonstandard ports.

## 13. DHCP

DHCP automatically provides network configuration such as an IP address, subnet prefix, default gateway, DNS servers, and lease duration.

The common DHCPv4 exchange is remembered as DORA:

```text
Discover → Offer → Request → Acknowledge
```

View Linux address and DHCP-related state:

```bash
ip address show
nmcli device show
journalctl -u NetworkManager
```

## 14. DNS

DNS translates names such as `example.com` into IP addresses and stores other records.

| Record | Purpose |
|---|---|
| A | Name to IPv4 address |
| AAAA | Name to IPv6 address |
| CNAME | Alias to another name |
| MX | Mail exchanger |
| NS | Authoritative name server |
| PTR | Reverse lookup |
| TXT | Text data and verification/policy information |

Useful commands:

```bash
dig example.com
dig A example.com
dig AAAA example.com
dig +short example.com
dig @1.1.1.1 example.com
dig -x 192.0.2.10
getent hosts example.com
resolvectl status
```

`/etc/hosts` provides local static mappings. `/etc/nsswitch.conf` controls lookup-source order. `/etc/resolv.conf` points to resolver configuration, but a network manager or local resolver may generate it.

## 15. Routing and default gateway

A router selects a path according to its routing table. Linux performs the same lookup when deciding where to send a packet.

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

The most specific matching route wins. If no more-specific route exists, the default route is used.

## 16. NAT

Network Address Translation changes address information as traffic crosses a device.

- Source NAT changes the source address, commonly for outbound Internet access.
- Destination NAT changes the destination address, commonly for port forwarding.
- PAT/NAPT allows many private hosts to share a public address by translating ports.

NAT conserves IPv4 addresses but is not a replacement for firewall policy.

## 17. VLANs

A VLAN creates a logical Layer 2 broadcast domain. Multiple VLANs can share switch infrastructure while remaining logically separated.

- An access port normally carries one VLAN for an endpoint.
- A trunk can carry multiple tagged VLANs between network devices or suitable hosts.
- Communication between VLANs requires Layer 3 routing and appropriate security policy.

On Linux, a VLAN interface may look like `eth0.20` and carry VLAN ID 20.

## 18. Linux networking commands

### Interfaces and addresses

```bash
ip -brief address
ip address show
ip link show
ip -s link show
nmcli device status
nmcli connection show
```

### Routes and neighbors

```bash
ip route show
ip route get 1.1.1.1
ip neigh show
```

### Listening ports and connections

```bash
ss -tulpen
ss -lntp
ss -s
```

### Connectivity and path

```bash
ping -c 4 127.0.0.1
ping -c 4 192.168.10.1
ping -c 4 1.1.1.1
tracepath example.com
traceroute example.com
```

### DNS and application testing

```bash
dig example.com
getent hosts example.com
curl -I https://example.com
curl -v https://example.com
nc -vz example.com 443
```

### Packet capture

```bash
sudo tcpdump -ni any
sudo tcpdump -ni eth0 host 192.0.2.10
sudo tcpdump -ni eth0 port 53
```

Capture only authorized traffic. Packet captures may contain credentials, tokens, personal information, or confidential application data.

## 19. Configuration examples with NetworkManager

List devices and connections:

```bash
nmcli device status
nmcli connection show
```

Example static IPv4 connection:

```bash
sudo nmcli connection add type ethernet ifname eth0 con-name static-eth0 \
  ipv4.method manual \
  ipv4.addresses 192.168.10.25/24 \
  ipv4.gateway 192.168.10.1 \
  ipv4.dns "192.168.10.10 1.1.1.1"

sudo nmcli connection up static-eth0
```

Use values appropriate for your lab. Incorrect remote-network changes can disconnect your session.

## 20. Layer-by-layer troubleshooting workflow

Use evidence and move from local checks toward remote dependencies.

1. Confirm the symptom, scope, recent changes, and affected users.
2. Check physical/link state: cable, Wi-Fi, interface state, errors.
3. Verify IP address and subnet prefix.
4. Verify neighbor resolution for local destinations.
5. Check the routing table and selected route.
6. Test loopback, local IP, gateway, remote IP, and then a hostname.
7. Check DNS separately from IP reachability.
8. Confirm the service is listening on the expected protocol and port.
9. Test firewall, security group, ACL, NAT, proxy, and load balancer paths.
10. Inspect logs and capture traffic when authorized.
11. Make one controlled change, verify the result, and document it.

### Useful interpretation

| Test result | Likely area to investigate |
|---|---|
| Loopback fails | Local TCP/IP stack or system issue |
| Gateway fails | Interface, subnet, VLAN, ARP/NDP, switch, or gateway |
| Remote IP works but name fails | DNS configuration or DNS service |
| Ping works but application fails | Port, listener, firewall, TLS, proxy, or application |
| Local listener exists but remote connection fails | Host/network firewall, routing, NAT, ACL, or service bind address |

## 21. Common troubleshooting scenarios

### Interface has no expected address

```bash
ip -brief address
nmcli device status
nmcli connection show --active
journalctl -u NetworkManager --since "15 minutes ago"
```

Check link state, active profile, DHCP response, static configuration, and duplicate addresses.

### IP connectivity works but DNS fails

```bash
ping -c 3 1.1.1.1
dig example.com
resolvectl status
cat /etc/resolv.conf
getent hosts example.com
```

Check resolver addresses, search domains, lookup order, firewall access to DNS, and the DNS server response.

### Service is not reachable

```bash
ss -lntp
curl -v http://127.0.0.1:8080
nc -vz SERVER_IP 8080
sudo firewall-cmd --list-all
```

Confirm that the process is running, listening on the correct address, using the expected port, and allowed through every security layer.

## 22. Basic network security

- use least-privilege firewall rules;
- expose only required services and interfaces;
- use SSH and TLS instead of plaintext alternatives;
- segment networks with VLANs/subnets and enforce policy between them;
- protect administrative interfaces and management networks;
- patch network services and remove unused listeners;
- authenticate and authorize remote access;
- monitor logs, traffic patterns, and configuration changes;
- protect DNS, DHCP, routing, and time sources;
- never run scans or packet captures without authorization.

## 23. Practical mini lab

Complete this on a Linux lab system.

### Task 1: Record the local configuration

```bash
ip -brief address
ip link show
ip route show
ip neigh show
resolvectl status 2>/dev/null || cat /etc/resolv.conf
```

Identify:

- active interface;
- IPv4/IPv6 addresses and prefixes;
- default gateway;
- DNS server;
- local subnet.

### Task 2: Test the path in stages

```bash
ping -c 3 127.0.0.1
ping -c 3 YOUR_GATEWAY
ping -c 3 1.1.1.1
getent hosts example.com
curl -I https://example.com
```

Do not literally type `YOUR_GATEWAY`; replace it with the gateway shown by `ip route`.

### Task 3: Inspect local sockets

```bash
ss -tulpen
ss -s
```

Choose one listening socket and identify its protocol, address, port, and owning process if permissions allow.

### Task 4: Observe DNS traffic

In terminal 1:

```bash
sudo tcpdump -ni any port 53
```

In terminal 2:

```bash
dig example.com
```

Stop `tcpdump` with `Ctrl+C`. Describe the query destination, transport protocol, and response.

## 24. Interview quick review

1. A switch forwards frames using MAC addresses; a router forwards packets using IP routes.
2. A default gateway carries traffic to destinations outside the local subnet.
3. ARP maps IPv4 addresses to MAC addresses on a local network.
4. TCP provides a reliable ordered byte stream; UDP provides best-effort datagrams.
5. DNS resolves names and stores records; DHCP assigns network configuration.
6. A `/24` has 256 total IPv4 addresses and traditionally 254 usable host addresses.
7. NAT changes address information; a firewall enforces traffic policy.
8. VLANs separate Layer 2 broadcast domains.
9. `ip`, `ss`, `dig`, `ping`, `tracepath`, `curl`, and `tcpdump` are core Linux troubleshooting tools.
10. Troubleshoot from the local link and configuration toward routing, DNS, ports, security controls, and the application.

## Final summary

```text
Name → DNS → IP address
Local IP → prefix decides local or remote
Local destination → ARP/NDP → switch → host
Remote destination → default gateway → routers → destination network
Application → TCP/UDP port → service
Troubleshooting → link → address → route → DNS → port → application
```

