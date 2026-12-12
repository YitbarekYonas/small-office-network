# Addressing Plan: Small Office

## 1. How I chose the LAN subnet

**Devices that need an address on the LAN**

| Device | Count |
|---|---|
| Staff PCs | 2 |
| Router LAN interface | 1 |
| Switch management (future) | 1 |
| Printer (future) | 1 |
| Growth (laptops, phones, a third staff member) | about 5 |
| **Total** | **about 10** |

**Host bits needed.** Usable hosts = 2^h - 2.

| Host bits (h) | Prefix | Usable hosts | Verdict |
|---|---|---|---|
| 3 | /29 | 6 | Too tight: only 1 spare after the 5 known devices |
| **4** | **/28** | **14** | **Fits about 10 with room to spare. Chosen.** |
| 5 | /27 | 30 | Works but wastes addresses |
| 8 | /24 | 254 | Works but is not the smallest network that works |

**Mask by hand.** /28 = 28 network bits = 11111111.11111111.11111111.11110000 = 255.255.255.240.
Block size = 256 - 240 = 16, so subnets start at 0, 16, 32, and so on.

**Private range.** 192.168.0.0/16 is the natural choice for a small office. I use 192.168.10.0/28.

| Item | Value |
|---|---|
| Network address | 192.168.10.0 |
| Mask | 255.255.255.240 (/28) |
| First usable | 192.168.10.1 |
| Last usable | 192.168.10.14 |
| Broadcast | 192.168.10.15 |
| Wildcard mask (for ACL/NAT later) | 0.0.0.15 |

## 2. LAN address allocation

| Range | Use | Assigned by |
|---|---|---|
| .1 | Router R1 (default gateway) | Static |
| .2 | Switch SW1 management (reserved, not yet configured) | Static |
| .3 | Printer (reserved) | Static |
| .4 to .14 | DHCP pool (11 addresses) | DHCP |

DHCP excluded range: .1 to .3, so the server never leases an address that is reserved.
DNS handed to clients: 198.51.100.10 (the lab WebServer acts as DNS). A real office would use the ISP's DNS or a public one.

## 3. ISP link

A point-to-point link needs exactly 2 addresses, so the right size is a /30 (2 host bits, 2 usable).
I use 203.0.113.0/30, a documentation range that is safe for labs.

| Item | Value |
|---|---|
| Network | 203.0.113.0 |
| Mask | 255.255.255.252 |
| ISP side (ISP Gi0/0) | 203.0.113.1 |
| Office side (R1 Gi0/1) | 203.0.113.2 |
| Broadcast | 203.0.113.3 |

## 4. Simulated internet

| Item | Value |
|---|---|
| Network | 198.51.100.0/24 (documentation range) |
| ISP Gi0/1 | 198.51.100.1 |
| WebServer | 198.51.100.10, gateway 198.51.100.1 |

None of the three subnets overlap.

## 5. Full IP table

| Device | Interface | IP address | Mask | Default gateway | Assigned |
|---|---|---|---|---|---|
| R1 | Gi0/0 (LAN) | 192.168.10.1 | 255.255.255.240 | n/a | Static |
| R1 | Gi0/1 (to ISP) | 203.0.113.2 | 255.255.255.252 | n/a | Static |
| ISP | Gi0/0 (to R1) | 203.0.113.1 | 255.255.255.252 | n/a | Static |
| ISP | Gi0/1 (to server) | 198.51.100.1 | 255.255.255.0 | n/a | Static |
| SW1 | none for now | n/a | n/a | n/a | n/a |
| PC1 | NIC | .4 to .14 | 255.255.255.240 | 192.168.10.1 | DHCP |
| PC2 | NIC | .4 to .14 | 255.255.255.240 | 192.168.10.1 | DHCP |
| WebServer | Fa0 | 198.51.100.10 | 255.255.255.0 | 198.51.100.1 | Static |

## 6. Routing

| Router | Route | Meaning |
|---|---|---|
| R1 | `0.0.0.0/0 via 203.0.113.1` | Default route: anything not local goes to the ISP |
| ISP | `192.168.10.0/28 via 203.0.113.2` | Return route: how replies find the office |

**Why the ISP needs a return route.** A ping needs a path in both directions. Without this route, the request reaches the server but the reply has no way back to 192.168.10.x. Symptom: the ping times out even though the outbound path is perfect. A real ISP would not need this if R1 used NAT, because replies would go to R1's public address.

## 7. Cabling (Day 4 rules)

| Link | Cable | Reason |
|---|---|---|
| PC1 to SW1 Fa0/1 | Straight-through | PC to switch (unlike devices) |
| PC2 to SW1 Fa0/2 | Straight-through | PC to switch |
| SW1 Fa0/24 to R1 Gi0/0 | Straight-through | Switch to router (unlike devices) |
| R1 Gi0/1 to ISP Gi0/0 | Crossover | Router to router (like devices) |
| ISP Gi0/1 to WebServer Fa0 | Crossover | Router to server (like devices) |
