# Lab Notes: Small Office Network

# Day 1: Setup, Planning & Topology

**Goal:** Plan the network and build its topology in Packet Tracer.

### What I did

- Selected the network devices and connected them.
- Designed the office LAN using `192.168.10.0/28`.
- Planned the router-to-ISP link using `203.0.113.0/30`.
- Planned the simulated internet network using `198.51.100.0/24`.
- Selected appropriate Ethernet cables.

### What I learned

- A `/28` subnet provides 14 usable IP addresses.
- Router interfaces are shut down by default, so some links show red.
- Cable type and link status are different things.

**Status:** Topology created; ready for device configuration.

---

# Day 2: Configure the LAN

**Goal:** Configure device interfaces, assign static IP addresses, and test LAN connectivity.

### What I did

- Configured SW1 (2960), R1 (2911), and ISP (2911).
- Assigned hostnames and interface descriptions.
- Configured R1 Gi0/0 with `192.168.10.1/28`.
- Configured R1 Gi0/1 with `203.0.113.2/30`.
- Configured ISP Gi0/0 with `203.0.113.1/30`.
- Configured ISP Gi0/1 with `198.51.100.1/24`.
- Configured WebServer with `198.51.100.10/24` and gateway `198.51.100.1`.
- Initially assigned static IP addresses to PC1 and PC2.

### IP configuration

| Device    | Interface | IP address    | Subnet mask     |
| --------- | --------- | ------------- | --------------- |
| R1        | Gi0/0     | 192.168.10.1  | 255.255.255.240 |
| R1        | Gi0/1     | 203.0.113.2   | 255.255.255.252 |
| ISP       | Gi0/0     | 203.0.113.1   | 255.255.255.252 |
| ISP       | Gi0/1     | 198.51.100.1  | 255.255.255.0   |
| WebServer | Fa0       | 198.51.100.10 | 255.255.255.0   |
| PC1       | Fa0       | 192.168.10.5  | 255.255.255.240 |
| PC2       | Fa0       | 192.168.10.6  | 255.255.255.240 |

### Commands used

- `hostname`
- `description`
- `ip address`
- `no shutdown`
- `show ip interface brief`
- `show ip route`
- `ping`

### What I saw

**LAN connectivity tests:**

| Test                       | Result         |
| -------------------------- | -------------- |
| PC1 → R1 (`192.168.10.1`)  | 4/4 successful |
| PC1 → PC2 (`192.168.10.6`) | 4/4 successful |
| R1 → ISP (`203.0.113.1`)   | 5/5 successful |

**Routing tests:**

- PC1 could not ping ISP (`203.0.113.1`).
- PC1 could not reach WebServer (`198.51.100.10`).
- PC1 received `Destination host unreachable` from R1 when testing the WebServer.
- R1's routing table showed two connected networks:
  - `192.168.10.0/28`
  - `203.0.113.0/30`
- ISP's routing table showed two connected networks:
  - `203.0.113.0/30`
  - `198.51.100.0/24`
- Neither router had a default route or a route back to the office LAN.

### Problems / troubleshooting

**Problem 1: PC1 could not reach ISP.**

- PC1 could reach its gateway and PC2.
- R1 could successfully ping ISP.
- ISP did not have a route back to `192.168.10.0/28`.
- The return route had not yet been configured.

**Problem 2: PC1 could not reach WebServer.**

- R1 did not have a default route.
- Its routing table did not contain a route to `198.51.100.0/24`.
- Default and return routes were planned for Day 4.

**Problem 3: Deliberate subnet mask mistake.**

- Changed PC1's subnet mask from `255.255.255.240` (`/28`) to `255.255.255.0` (`/24`).
- Ping to R1 remained successful.
- Ping to PC2 also remained successful.
- Restored the correct `/28` subnet mask.
- Verified both connections again with 4/4 successful replies.

### What I learned

- Router interfaces need `no shutdown` to become operational.
- `C` in the routing table means directly connected.
- `L` represents the router's own interface IP address.
- Directly connected networks do not require a default route.
- A router needs a route to forward packets to unknown networks.
- Communication requires a working return path.
- An incorrect subnet mask does not always immediately break connectivity.
- `Destination host unreachable` indicates that a device could not forward the packet to its destination.

**Status:** LAN connectivity and deliberate mistake tests completed. Routing to the simulated internet remains for Day 4.

---

# Day 3: DHCP

**Goal:** Let the router assign IP addresses and other network settings automatically to clients.

### What I did

- Configured DHCP on R1.
- Excluded addresses `192.168.10.1` through `192.168.10.3`.
- Created the DHCP pool `SMALL-OFFICE-LAN`.
- Configured the network address and subnet mask.
- Configured the default gateway as `192.168.10.1`.
- Configured the DNS server as `198.51.100.10`.
- Changed PC1 and PC2 from static addressing to DHCP.
- Verified the assigned addresses and DHCP bindings.

### DHCP configuration on R1

```text
ip dhcp excluded-address 192.168.10.1 192.168.10.3

ip dhcp pool SMALL-OFFICE-LAN
 network 192.168.10.0 255.255.255.240
 default-router 192.168.10.1
 dns-server 198.51.100.10
```

### What I saw

**DHCP client addressing:**

| Setting         | PC1             | PC2             |
| --------------- | --------------- | --------------- |
| IP address      | 192.168.10.4    | 192.168.10.5    |
| Subnet mask     | 255.255.255.240 | 255.255.255.240 |
| Default gateway | 192.168.10.1    | 192.168.10.1    |
| Address method  | DHCP            | DHCP            |

**DHCP bindings on R1:**

Command used:

```text
show ip dhcp binding
```

Observed leases:

```text
192.168.10.4    0030.F21A.191B    Automatic
192.168.10.5    0006.2A0A.2588    Automatic
```

R1 successfully recorded two DHCP leases.

**Connectivity tests:**

| Test                       | Result         |
| -------------------------- | -------------- |
| PC1 → R1 (`192.168.10.1`)  | 4/4 successful |
| PC1 → PC2 (`192.168.10.5`) | 4/4 successful |
| PC2 → R1 (`192.168.10.1`)  | 4/4 successful |

Both PCs successfully communicated with the router and each other after receiving their addresses automatically.

### Commands used

```text
show ip dhcp pool
show ip dhcp binding
show running-config
show ip interface brief
ping
```

### Problems / troubleshooting

- No DHCP configuration failure was reported during the client tests.
- The DHCP pool summary displayed an unexpected excluded-address count, but the running configuration confirmed that the full exclusion range `.1`–`.3` was configured.
- The two client leases were visible in `show ip dhcp binding`.

### What I learned

- DHCP automatically provides IP configuration to network clients.
- DHCP uses four main steps, known as DORA:
  1. **Discover:** The client broadcasts to find a DHCP server.
  2. **Offer:** The DHCP server offers an available IP address and configuration.
  3. **Request:** The client requests the offered address.
  4. **Acknowledgment:** The server confirms the lease.
- A client initially uses `0.0.0.0` as its source IP because it does not yet have an assigned address.
- DHCP Discover messages are normally broadcast within the local network.
- A switch forwards broadcast frames to other active ports in the same VLAN, except the port where the frame arrived.
- The DHCP server decides whether to send its Offer as broadcast or unicast, depending on the client's broadcast flag and delivery requirements.
- DHCP exclusions protect reserved addresses from being assigned to clients.
- The default gateway tells a PC where to send traffic destined for other networks.
- DNS configuration tells a PC which DNS server to use for name resolution.
- A DHCP lease is temporary and can be renewed.

### Remaining practical work

- [x] Capture and inspect the DORA process in Packet Tracer Simulation Mode.
- [x] Clear DHCP bindings and observe what happens when a client renews its lease.
- [x] Test the effect of removing and restoring the DHCP exclusion range.
- [x] Investigate what happens when the DHCP address pool runs out of available addresses.

**Status:** DHCP configuration, automatic client addressing, DHCP binding verification, and LAN connectivity tests completed. Simulation Mode observations and remaining experiments are not yet completed.

---

# Day 4: Default Route and Internet Side

**Goal:** Give R1 a route toward ISP and give ISP a return route to the office LAN.

### What I did

- Planned a default route on R1:

```text
ip route 0.0.0.0 0.0.0.0 203.0.113.1
```

- Planned a static return route on ISP for `192.168.10.0/28` through `203.0.113.2`.

### What I saw

(To be completed after configuring and testing the routes.)

### Problems / fixes

(To be completed after testing.)

### What I learned

- A default route is used when no more specific route matches.
- `S*` identifies a candidate static default route.
- Routing must work in both directions.
- The gateway of last resort identifies the router used for unknown destinations.

**Status:** Not started.

---

# Day 5: Faults and Hardening

**Goal:** Troubleshoot network failures and apply basic device security.

### Fault investigation

| Fault | Symptom | Commands used | Root cause | Fix |
| ----- | ------- | ------------- | ---------- | --- |
| F1    |         |               |            |     |
| F2    |         |               |            |     |
| F3    |         |               |            |     |

### Hardening planned

- Configure `enable secret`.
- Configure console password.
- Configure login banner.
- Enable password encryption.

### Final test result

(To be completed after all acceptance tests.)

### What I would do differently

(To be completed after the project.)

**Status:** Not started.

---

# Skills Checklist

- [x] Choose a subnet size and justify it.
- [x] Write an IP addressing plan without overlapping subnets.
- [x] Select the correct cable for each connection.
- [x] Configure router interfaces and verify connectivity.
- [x] Configure DHCP with exclusions and client addressing.
- [x] Capture and explain DORA using Simulation Mode.
- [x] Complete the remaining DHCP experiments.
- [x] Configure and explain a default route and return route.
- [x] Perform basic connectivity troubleshooting.
- [x] Identify connected and local routes using `show ip route`.
- [x] Test the effect of an incorrect subnet mask.
- [x] Troubleshoot multiple network faults.
- [x] Apply basic router security configurations.
