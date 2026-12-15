# Day 4: Default Route, Return Route, End-to-End Testing (2 hours)

**Goal:** Configure routing in both directions so the office PCs can communicate with the simulated internet and access a web server.

## Background (20 min)

- A router forwards packets using the **most specific matching route** in its routing table.
- A **default route** (`0.0.0.0/0`) matches any IPv4 destination, but it is the least specific route. It is used only when no more specific route matches.
- Routing must work in **both directions**. The ISP also needs a route back to the office LAN (`192.168.10.0/28`).
- Without a return route, a request may reach its destination, but the reply may not find its way back.

## Step 1 (15 min): Inspect the Initial Routing Table

Before configuring the default route, I checked the routing table on R1:

```cisco
R1# show ip route
```

The routing table contained these directly connected networks:

```text
C 192.168.10.0/28 is directly connected, GigabitEthernet0/0
L 192.168.10.1/32 is directly connected, GigabitEthernet0/0

C 203.0.113.0/30 is directly connected, GigabitEthernet0/1
L 203.0.113.2/32 is directly connected, GigabitEthernet0/1
```

**Observations:**

- `C` means directly connected network.
- `L` means the local IP address assigned to the router interface.
- R1 knew its LAN and ISP-connected networks.
- The gateway of last resort was not set, meaning R1 had no default route.

## Step 2 (10 min): Configure the Default Route on R1

I configured a static default route pointing to the ISP router:

```cisco
R1# configure terminal
R1(config)# ip route 0.0.0.0 0.0.0.0 203.0.113.1
R1(config)# end
R1# show ip route
```

**Verified output:**

```text
Gateway of last resort is 203.0.113.1 to network 0.0.0.0

S* 0.0.0.0/0 [1/0] via 203.0.113.1
```

**Explanation:**

- `S` = Static route.
- `*` = Candidate default route.
- `0.0.0.0/0` = Matches any IPv4 destination when no more specific route exists.
- `[1/0]` = Administrative distance 1 and metric 0.
- `via 203.0.113.1` = Forward packets to the ISP router.

**Result:** R1 successfully learned where to send packets destined for networks outside its directly connected networks.

## Step 3 (10 min): Test Before Configuring the Return Route

Before adding the ISP return route, I performed connectivity tests.

**From PC1:**

```text
C:\> ping 203.0.113.1
Request timed out.
```

```text
C:\> ping 198.51.100.10
Request timed out.
```

**From R1:**

```cisco
R1# ping 198.51.100.10
```

Result: 5 out of 5 packets succeeded.

**Explanation:**

R1's ping used its ISP-facing interface address (`203.0.113.2`) as the source address. The ISP knows the `203.0.113.0/30` network because it is directly connected.

PC1, however, used `192.168.10.4` as its source address. The ISP did not yet have a route back to the office LAN (`192.168.10.0/28`).

Therefore, the difference was the return path. The ISP could not route replies to PC1 before the return route was configured.

## Step 4 (10 min): Configure the Return Route on ISP

I configured a static route on the ISP router pointing back to the office LAN through R1:

```cisco
ISP# configure terminal
ISP(config)# ip route 192.168.10.0 255.255.255.240 203.0.113.2
ISP(config)# end
ISP# show ip route
```

**Verified output:**

```text
S 192.168.10.0/28 [1/0] via 203.0.113.2
```

The ISP routing table also showed its directly connected networks:

```text
C 198.51.100.0/24 is directly connected, GigabitEthernet0/1
L 198.51.100.1/32 is directly connected, GigabitEthernet0/1

C 203.0.113.0/30 is directly connected, GigabitEthernet0/0
L 203.0.113.1/32 is directly connected, GigabitEthernet0/0
```

**Result:** The ISP now knows that packets destined for `192.168.10.0/28` must be forwarded to R1 at `203.0.113.2`.

## Step 5 (20 min): Run Acceptance Tests

After configuring both routes, I tested connectivity from the office network.

| Test | Description | Actual result | Status |
|---|---|---|---|
| 1 | PC1 receives DHCP address | `192.168.10.4/28` | PASS |
| 2 | PC2 receives DHCP address | `192.168.10.5/28` | PASS |
| 3 | PC1 to PC2 | 4/4 successful | PASS |
| 4 | PC1 to R1 gateway | 4/4 successful | PASS |
| 5 | PC1 to ISP (`203.0.113.1`) | 4/4 successful | PASS |
| 6 | PC1 to WebServer (`198.51.100.10`) | 4/4 successful on retry | PASS |
| 7 | Traceroute to WebServer | Three hops completed | PASS |
| 8 | R1 default route | `S* 0.0.0.0/0` verified | PASS |
| 9 | DHCP bindings | Both PC leases visible | PASS |
| 10 | R1 interface status | Gi0/0 and Gi0/1 up/up | PASS |
| 11 | ISP return route | Static route visible | PASS |
| 12 | Web page access | Default Packet Tracer page opened | PASS |

**Traceroute from PC1:**

```text
C:\> tracert 198.51.100.10

1    192.168.10.1
2    203.0.113.1
3    198.51.100.10

Trace complete.
```

**Explanation:**

The three hops represent:

1. R1 — Office default gateway.
2. ISP — Next router in the path.
3. WebServer — Destination.

**Interface verification on R1:**

```cisco
R1# show ip interface brief
```

| Interface | IP address | Status | Protocol |
|---|---|---|---|
| GigabitEthernet0/0 | 192.168.10.1 | up | up |
| GigabitEthernet0/1 | 203.0.113.2 | up | up |
| GigabitEthernet0/2 | Unassigned | administratively down | down |
| Vlan1 | Unassigned | administratively down | down |

The unused interfaces being administratively down is normal for this topology.

**DHCP binding verification:**

```cisco
R1# show ip dhcp binding
```

Both DHCP clients were visible:

```text
192.168.10.5     0006.2A0A.2588    Automatic
192.168.10.4     0030.F21A.191B    Automatic
```

## Step 6 (20 min): HTTP and DNS Tests

### HTTP test

On the WebServer, I opened **Services → HTTP** and confirmed that HTTP was enabled.

From PC1, I opened **Desktop → Web Browser** and visited:

```text
http://198.51.100.10
```

**Result:** The Cisco Packet Tracer default web page opened successfully.

This confirmed that application-level HTTP communication worked across the office network, R1, ISP, and WebServer.

### DNS test

On the WebServer, I opened **Services → DNS**, enabled DNS, and added this A record:

| Field | Value |
|---|---|
| Name | `www.smalloffice.test` |
| Type | A Record |
| Address | `198.51.100.10` |

The PC received the DNS server address through the DHCP pool configuration:

```cisco
dns-server 198.51.100.10
```

From PC1, I tested:

```text
C:\> ping www.smalloffice.test
```

**Verified result:**

```text
Pinging 198.51.100.10 with 32 bytes of data:

Reply from 198.51.100.10: bytes=32 time=29ms TTL=126
Reply from 198.51.100.10: bytes=32 time<1ms TTL=126
Reply from 198.51.100.10: bytes=32 time<1ms TTL=126
Reply from 198.51.100.10: bytes=32 time=46ms TTL=126

Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

**Result:** DNS successfully resolved `www.smalloffice.test` to `198.51.100.10`, and all four ping requests succeeded.

## Step 7 (15 min): Save the Configuration

I saved the running configurations on both routers:

```cisco
R1# copy running-config startup-config
ISP# copy running-config startup-config
```

I also saved the Packet Tracer project as:

```text
packet-tracer/day4-routing.pkt
```

The final router configurations should be maintained in:

```text
configs/R1.txt
configs/ISP.txt
```

## Important Concepts Learned

### 1. Why does R1 need a default route?

R1 knows its directly connected networks, but it does not know every external network. The default route tells it to forward unknown destinations to the ISP.

### 2. Why does the ISP need a return route?

The ISP needs to know how to reach the office LAN. Without that route, replies to private office addresses cannot return to the PCs in this lab.

### 3. Why would a real ISP not need this private-subnet return route when NAT is used?

With NAT, the office router translates a private source address such as `192.168.10.4` into an external address on its WAN interface. The ISP sends the reply to that external address, and R1 translates it back to the original private address.

This lab deliberately uses static routing without NAT so that bidirectional routing can be understood clearly.

## Day 4 Checkpoint

**Result: Core routing, connectivity, HTTP, and DNS tests passed.**

I successfully:

- Configured a default route on R1.
- Configured a return route on the ISP.
- Verified both routing tables.
- Tested connectivity between PCs, routers, and the WebServer.
- Used traceroute to understand the packet path.
- Verified DHCP bindings and router interfaces.
- Accessed the WebServer using HTTP.
- Resolved a domain name using DNS.

**Commit message:**

```text
Day 4: default route, return route, end-to-end tests passing
```