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

------------------------------------------------------------------------

# Day 2: Configure the LAN

**Goal:** Configure device interfaces, assign static IP addresses, and
test LAN connectivity.

### What I did

- Configured SW1 (2960), R1 (2911), and ISP (2911).
- Assigned hostnames and interface descriptions.
- Configured R1 Gi0/0 with `192.168.10.1/28`.
- Configured R1 Gi0/1 with `203.0.113.2/30`.
- Configured ISP Gi0/0 with `203.0.113.1/30`.
- Configured ISP Gi0/1 with `198.51.100.1/24`.
- Configured WebServer with `198.51.100.10/24` and gateway
  `198.51.100.1`.
- Initially assigned static IP addresses to PC1 and PC2.

### IP configuration

| Device    | Interface | IP address    | Subnet mask     |
|-----------|-----------|---------------|-----------------|
| R1        | Gi0/0     | 192.168.10.1  | 255.255.255.240 |
| R1        | Gi0/1     | 203.0.113.2   | 255.255.255.252 |
| ISP       | Gi0/0     | 203.0.113.1   | 255.255.255.252 |
| ISP       | Gi0/1     | 198.51.100.1  | 255.255.255.0   |
| WebServer | Fa0       | 198.51.100.10 | 255.255.255.0   |
| PC1       | Fa0       | 192.168.10.5  | 255.255.255.240 |
| PC2       | Fa0       | 192.168.10.6  | 255.255.255.240 |

*Note: The PC addresses above represent the initial static addressing
stage. The final DHCP assignments are documented under Day 3.*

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
|----------------------------|----------------|
| PC1 → R1 (`192.168.10.1`)  | 4/4 successful |
| PC1 → PC2 (`192.168.10.6`) | 4/4 successful |
| R1 → ISP (`203.0.113.1`)   | 5/5 successful |

**Routing tests:**

- PC1 could not ping ISP (`203.0.113.1`).
- PC1 could not reach WebServer (`198.51.100.10`).
- PC1 received `Destination host unreachable` from R1 when testing the
  WebServer.
- R1's routing table showed two connected networks:
  - `192.168.10.0/28`
  - `203.0.113.0/30`
- ISP's routing table showed two connected networks:
  - `203.0.113.0/30`
  - `198.51.100.0/24`
- Neither router initially had the required routes for complete
  end-to-end communication.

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

- Changed PC1's subnet mask from `255.255.255.240` (`/28`) to
  `255.255.255.0` (`/24`).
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
- An incorrect subnet mask does not always immediately break
  connectivity.
- `Destination host unreachable` indicates that a device could not
  forward the packet to its destination.

**Status:** LAN connectivity and deliberate mistake tests completed.
Routing to the simulated internet was completed on Day 4.

------------------------------------------------------------------------

# Day 3: DHCP

**Goal:** Let the router assign IP addresses and other network settings
automatically to clients.

### What I did

- Configured DHCP on R1.
- Excluded addresses `192.168.10.1` through `192.168.10.3`.
- Created the DHCP pool `SMALL-OFFICE-LAN`.
- Configured the network address and subnet mask.
- Configured the default gateway as `192.168.10.1`.
- Configured the DNS server as `198.51.100.10`.
- Changed PC1 and PC2 from static addressing to DHCP.
- Verified the assigned addresses and DHCP bindings.
- Inspected DHCP message exchanges using Simulation Mode.
- Completed the remaining DHCP experiments.

### DHCP configuration on R1

``` cisco
ip dhcp excluded-address 192.168.10.1 192.168.10.3

ip dhcp pool SMALL-OFFICE-LAN
 network 192.168.10.0 255.255.255.240
 default-router 192.168.10.1
 dns-server 198.51.100.10
```

### What I saw

**DHCP client addressing:**

| Setting         | PC1             | PC2             |
|-----------------|-----------------|-----------------|
| IP address      | 192.168.10.5    | 192.168.10.4    |
| Subnet mask     | 255.255.255.240 | 255.255.255.240 |
| Default gateway | 192.168.10.1    | 192.168.10.1    |
| Address method  | DHCP            | DHCP            |

**DHCP bindings on R1:**

Command used:

``` cisco
show ip dhcp binding
```

Observed leases:

``` text
192.168.10.4    0030.F21A.191B    Automatic
192.168.10.5    0006.2A0A.2588    Automatic
```

R1 successfully recorded two DHCP leases.

**Connectivity tests:**

| Test                       | Result         |
|----------------------------|----------------|
| PC1 → R1 (`192.168.10.1`)  | 4/4 successful |
| PC1 → PC2 (`192.168.10.4`) | 4/4 successful |
| PC2 → R1 (`192.168.10.1`)  | 4/4 successful |

Both PCs successfully communicated with the router and each other after
receiving their addresses automatically.

### Commands used

``` cisco
show ip dhcp pool
show ip dhcp binding
show running-config
show ip interface brief
```

Additional PC command:

``` cmd
ipconfig
```

### Problems / troubleshooting

- No DHCP configuration failure was reported during the client tests.
- The DHCP pool summary displayed an unexpected excluded-address count,
  but the running configuration confirmed that the full exclusion range
  `.1`–`.3` was configured.
- The two client leases were visible in `show ip dhcp binding`.

### What I learned

- DHCP automatically provides IP configuration to network clients.
- DHCP uses four main steps, known as DORA:
  1.  **Discover:** The client broadcasts to find a DHCP server.
  2.  **Offer:** The DHCP server offers an available IP address and
      configuration.
  3.  **Request:** The client requests the offered address.
  4.  **Acknowledgment:** The server confirms the lease.
- A client initially uses `0.0.0.0` as its source IP because it does not
  yet have an assigned address.
- DHCP Discover messages are normally broadcast within the local
  network.
- A switch forwards broadcast frames to other active ports in the same
  VLAN, except the port where the frame arrived.
- The DHCP server decides whether to send its Offer as broadcast or
  unicast, depending on the client's broadcast flag and delivery
  requirements.
- DHCP exclusions protect reserved addresses from being assigned to
  clients.
- The default gateway tells a PC where to send traffic destined for
  other networks.
- DNS configuration tells a PC which DNS server to use for name
  resolution.
- A DHCP lease is temporary and can be renewed.

**Status:** DHCP configuration, automatic client addressing, DHCP
binding verification, DORA Simulation Mode observations, remaining
experiments, and LAN connectivity tests completed.

------------------------------------------------------------------------

# Day 4: Default Route, Return Route and End-to-End Testing

**Goal:** Configure routing in both directions so office PCs can
communicate with the simulated internet and access the WebServer.

### What I did

- Inspected R1's routing table before adding a default route.
- Configured a static default route on R1 pointing to the ISP.
- Tested connectivity before configuring the ISP return route.
- Observed the difference between a ping from R1 and a ping from PC1.
- Configured a static return route on ISP for the office LAN.
- Verified both routing tables.
- Tested connectivity between PC1, ISP, and WebServer.
- Used traceroute to observe the packet path.
- Verified DHCP bindings and R1 interface status.
- Enabled HTTP and DNS services on the WebServer.
- Tested HTTP access using the server IP address.
- Configured and tested a DNS A record.

### Step 1: Inspect the initial routing table

Command used:

``` cisco
R1# show ip route
```

Before adding the default route, R1 had these directly connected routes:

``` text
C 192.168.10.0/28 is directly connected, GigabitEthernet0/0
L 192.168.10.1/32 is directly connected, GigabitEthernet0/0

C 203.0.113.0/30 is directly connected, GigabitEthernet0/1
L 203.0.113.2/32 is directly connected, GigabitEthernet0/1
```

**What I observed:**

- `C` means directly connected network.
- `L` means the router's own interface IP address.
- R1 knew its LAN and ISP-connected networks.
- The gateway of last resort was not set.

### Step 2: Configure the default route on R1

Configuration:

``` cisco
R1# configure terminal
R1(config)# ip route 0.0.0.0 0.0.0.0 203.0.113.1
R1(config)# end
R1# show ip route
```

**Verified output:**

``` text
Gateway of last resort is 203.0.113.1 to network 0.0.0.0

S* 0.0.0.0/0 [1/0] via 203.0.113.1
```

**What I learned:**

- `S` means static route.
- `*` identifies a candidate default route.
- `0.0.0.0/0` matches any IPv4 destination when no more specific route
  matches.
- `[1/0]` means administrative distance 1 and metric 0.
- `via 203.0.113.1` identifies the next-hop ISP router.

**Result:** R1 successfully installed its default route toward ISP.

### Step 3: Test before configuring the return route

Before adding the ISP return route, I tested connectivity.

**From PC1:**

``` text
C:\> ping 203.0.113.1
Request timed out.
```

``` text
C:\> ping 198.51.100.10
Request timed out.
```

**From R1:**

``` cisco
R1# ping 198.51.100.10
```

Result: 5/5 successful.

**What I learned:**

R1's ping used its ISP-facing interface address (`203.0.113.2`) as the
source address. ISP knows the `203.0.113.0/30` network because it is
directly connected.

PC1 used its private LAN address as its source address. ISP did not yet
have a route back to the office LAN (`192.168.10.0/28`).

Therefore, the return path was the important difference. The ISP needed
a route to reach PC1's network.

### Step 4: Configure the return route on ISP

Configuration:

``` cisco
ISP# configure terminal
ISP(config)# ip route 192.168.10.0 255.255.255.240 203.0.113.2
ISP(config)# end
ISP# show ip route
```

**Verified output:**

``` text
S 192.168.10.0/28 [1/0] via 203.0.113.2
```

ISP also had these directly connected routes:

``` text
C 198.51.100.0/24 is directly connected, GigabitEthernet0/1
L 198.51.100.1/32 is directly connected, GigabitEthernet0/1

C 203.0.113.0/30 is directly connected, GigabitEthernet0/0
L 203.0.113.1/32 is directly connected, GigabitEthernet0/0
```

**Result:** ISP now knows to forward packets destined for
`192.168.10.0/28` to R1 at `203.0.113.2`.

### Step 5: End-to-end acceptance tests

After configuring both routes, I tested connectivity from PC1.

| Test                              | Actual result                     | Status |
|-----------------------------------|-----------------------------------|--------|
| PC1 receives DHCP address         | `192.168.10.5/28`                 | PASS   |
| PC2 receives DHCP address         | `192.168.10.4/28`                 | PASS   |
| PC1 → PC2                         | 4/4 successful                    | PASS   |
| PC1 → R1 gateway                  | 4/4 successful                    | PASS   |
| PC1 → ISP (`203.0.113.1`)         | 4/4 successful                    | PASS   |
| PC1 → WebServer (`198.51.100.10`) | 4/4 successful on retry           | PASS   |
| Traceroute to WebServer           | Three hops completed              | PASS   |
| R1 default route                  | `S* 0.0.0.0/0` verified           | PASS   |
| DHCP bindings                     | Both PC leases visible            | PASS   |
| R1 interface status               | Gi0/0 and Gi0/1 up/up             | PASS   |
| ISP return route                  | Static route visible              | PASS   |
| HTTP page access                  | Default Packet Tracer page opened | PASS   |

**Traceroute from PC1:**

``` text
C:\> tracert 198.51.100.10

1    192.168.10.1
2    203.0.113.1
3    198.51.100.10

Trace complete.
```

**Explanation of the three hops:**

1.  `192.168.10.1` — R1, the office default gateway.
2.  `203.0.113.1` — ISP router.
3.  `198.51.100.10` — Destination WebServer.

**R1 interface verification:**

``` cisco
R1# show ip interface brief
```

| Interface          | IP address   | Status                | Protocol |
|--------------------|--------------|-----------------------|----------|
| GigabitEthernet0/0 | 192.168.10.1 | up                    | up       |
| GigabitEthernet0/1 | 203.0.113.2  | up                    | up       |
| GigabitEthernet0/2 | Unassigned   | administratively down | down     |
| Vlan1              | Unassigned   | administratively down | down     |

The unused interfaces being administratively down is normal for this
topology.

**DHCP binding verification:**

``` cisco
R1# show ip dhcp binding
```

Observed leases:

``` text
192.168.10.5     0006.2A0A.2588    Automatic
192.168.10.4     0030.F21A.191B    Automatic
```

Both DHCP client leases were visible on R1.

### Step 6: HTTP and DNS tests

**HTTP test**

On the WebServer, I opened **Services → HTTP** and confirmed that HTTP
was enabled.

From PC1, I opened **Desktop → Web Browser** and visited:

``` text
http://198.51.100.10
```

**Result:** The Cisco Packet Tracer default web page opened
successfully.

This confirmed that HTTP communication worked across the office network,
R1, ISP, and WebServer.

**DNS test**

On the WebServer, I opened **Services → DNS**, enabled DNS, and added
this A record:

| Field   | Value                  |
|---------|------------------------|
| Name    | `www.smalloffice.test` |
| Type    | A Record               |
| Address | `198.51.100.10`        |

The DNS server address was configured in the DHCP pool:

``` cisco
dns-server 198.51.100.10
```

From PC1, I tested:

``` text
C:\> ping www.smalloffice.test
```

**Verified result:** DNS successfully resolved `www.smalloffice.test` to
`198.51.100.10`, and all four ping requests succeeded.

### Problems / troubleshooting

**Problem 1: PC1 could not initially reach ISP or WebServer.**

- R1's default route was configured.
- ISP did not have a return route to the office LAN.
- Added a static return route through R1.
- PC1 could then successfully ping ISP and WebServer.

**Problem 2: First WebServer ping timed out after configuring the return
route.**

- The first ping attempt timed out.
- A subsequent ping succeeded with 4/4 replies.
- The successful retry confirmed end-to-end connectivity.

### What I learned

- A router uses the most specific matching route in its routing table.
- A default route is used when no more specific route matches.
- `S*` identifies a candidate static default route.
- The gateway of last resort identifies where unknown destinations are
  forwarded.
- Routing must work in both directions for successful communication.
- A router can successfully reach a destination while a PC cannot,
  because their source networks may have different return-routing
  requirements.
- A real office using NAT normally does not require the ISP to have a
  specific return route to its private LAN subnet. NAT translates
  private source addresses into an external address before forwarding
  traffic.
- Traceroute helps identify the routers a packet passes through.
- DNS translates domain names into IP addresses.
- HTTP allows a browser to request and receive web content from a
  server.

### Save and project files

Saved the running configurations on both routers:

``` cisco
R1# copy running-config startup-config
ISP# copy running-config startup-config
```

The Packet Tracer project was maintained in:

``` text
packet-tracer/
```

Final configuration files to maintain:

``` text
configs/R1.txt
configs/ISP.txt
```

### Day 4 checkpoint

**Status:** Core routing, end-to-end connectivity, HTTP, and DNS tests
completed successfully.

- [x] Configure and verify the R1 default route.
- [x] Configure and verify the ISP return route.
- [x] Test PC-to-ISP communication.
- [x] Test PC-to-WebServer communication.
- [x] Run traceroute and identify the three hops.
- [x] Verify DHCP bindings.
- [x] Verify R1 interface status.
- [x] Access the WebServer using HTTP.
- [x] Resolve the DNS name using PC1.
- [x] Save the router configurations.

**Commit message:**

``` text
Day 4: default route, return route, end-to-end tests passing
```

------------------------------------------------------------------------

# Day 5: Fault Troubleshooting and Basic Network Security

**Goal:** Deliberately introduce network faults, identify their causes,
restore normal operation, and apply basic security configurations to the
routers and switch.

## 1. Fault investigation

During this session, I tested how different configuration mistakes
affect communication in the office network.

### Fault F1: Shut down the LAN interface on R1

**What I changed**

I deliberately shut down R1's LAN-facing interface:

``` cisco
R1# configure terminal
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# shutdown
R1(config-if)# end
```

**Observed results**

- PC1 could no longer ping its default gateway (`192.168.10.1`).
- PC1 could still ping PC2 (`192.168.10.4`).
- R1 showed GigabitEthernet0/0 as administratively down/down.

**Root cause**

The router's LAN interface was administratively disabled. Therefore, the
router could no longer communicate through that interface.

However, PC1 and PC2 were connected to the same switch and could still
communicate locally without passing through R1.

**Fix**

Restored the interface:

``` cisco
R1# configure terminal
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# no shutdown
R1(config-if)# end
```

**Verification**

- R1's LAN interface returned to up/up.
- PC1 successfully pinged the gateway again.
- PC1 successfully communicated with PC2.
- External connectivity and DNS tests succeeded again.

**What I learned**

A router interface can be disabled administratively. Communication
between devices on the same LAN may continue even when their gateway is
unavailable.

### Fault F2: Incorrect subnet mask on PC1

**What I changed**

I temporarily changed PC1's subnet mask from:

``` text
255.255.255.240
```

to:

``` text
255.255.255.0
```

The PC's IP address and default gateway remained unchanged.

**Observed results**

- PC1 displayed the incorrect `/24` subnet mask.
- PC1 could still ping R1 (`192.168.10.1`).
- PC1 could still ping PC2 (`192.168.10.4`).
- PC1 could still ping ISP (`203.0.113.1`).
- PC1 could still ping WebServer (`198.51.100.10`).

**Root cause**

The incorrect `/24` mask made PC1 believe that a larger range of
addresses belonged to its local network.

The tests still succeeded because the actual office devices being tested
were within the range that PC1 considered local, while traffic to the
remote network could still use the configured gateway.

This experiment showed that an incorrect subnet mask does not
necessarily produce an immediate connectivity failure.

**Fix**

Restored PC1 to DHCP so it could receive the correct network
configuration automatically.

**What I learned**

The subnet mask determines which destinations a host considers local and
which destinations require forwarding through the default gateway. A
wrong mask can cause problems even when a few basic ping tests still
work.

### Fault F3: Incorrect DNS server

**What I changed**

I deliberately configured an incorrect DNS server address on PC1:

``` text
192.168.10.99
```

**Observed results**

The following IP-based test succeeded:

``` cmd
ping 198.51.100.10
```

However, the domain-name test failed:

``` cmd
ping www.smalloffice.test
```

The PC displayed:

``` text
Ping request could not find host www.smalloffice.test.
```

**Root cause**

PC1 could communicate with the WebServer using its IP address, but it
could not resolve the domain name because its DNS server setting was
incorrect.

**Fix**

Restored PC1 to DHCP, allowing it to receive the configured DNS server
address from R1.

**Verification**

The domain-name test succeeded again:

``` cmd
ping www.smalloffice.test
```

The name resolved to `198.51.100.10`, and all four ping requests
received replies.

**What I learned**

IP connectivity and DNS resolution are different services. A device can
reach a server by IP address even when DNS is not working.

## 2. Basic security hardening

After completing the fault experiments, I applied basic security
configurations to R1, ISP, and SW1.

The objective was to protect device access through the console and
privileged EXEC mode, display an access warning, and disable unused
remote VTY access while SSH configuration remains outside the current
scope.

### R1 security configuration

Commands applied:

``` cisco
enable
configure terminal

enable secret StrongLabEnable2026
service password-encryption

banner motd #WARNING: Authorized access only. Unauthorized access is prohibited.#

line console 0
 password StrongLabConsole2026
 login
 logging synchronous
 exit

line vty 0 4
 transport input none
 exit

end
```

**Verification**

Used:

``` cisco
show running-config
```

The output confirmed:

- An `enable secret` was configured.
- `service password-encryption` was enabled.
- The warning banner was present.
- The console password and `login` command were configured.
- `logging synchronous` was configured.
- VTY access was disabled using `transport input none`.

### ISP security configuration

Commands applied:

``` cisco
enable
configure terminal

enable secret StrongLabISP2026
service password-encryption

banner motd #WARNING: Authorized access only.#

line console 0
 password StrongLabISPConsole2026
 login
 logging synchronous
 exit

line vty 0 4
 transport input none
 exit

end
```

**Verification**

Used:

``` cisco
show running-config
```

The output confirmed:

- An `enable secret` was configured.
- Password encryption service was enabled.
- The warning banner was present.
- The console password and login requirement were configured.
- Console logging synchronization was enabled.
- VTY remote access was disabled.

The ISP's original interface addressing and static return route were
retained during this security configuration.

### SW1 security configuration

Commands applied:

``` cisco
enable
configure terminal

enable secret StrongLabSwitch2026
service password-encryption

banner motd #WARNING: Authorized access only.#

line console 0
 password StrongLabSwitchConsole2026
 login
 logging synchronous
 exit

line vty 0 15
 transport input none
 exit

end
```

**Verification**

Used:

``` cisco
show running-config
```

The output confirmed:

- An `enable secret` was configured.
- Password encryption service was enabled.
- The warning banner was present.
- The console password and login requirement were configured.
- Console logging synchronization was enabled.
- All VTY lines were configured with `transport input none`.

The active switch connections were preserved:

| Switch port | Connected device |
|-------------|------------------|
| Fa0/1       | PC1              |
| Fa0/2       | PC2              |
| Fa0/24      | R1 Gi0/0         |

No active switch ports were shut down during the security configuration.

### Important security lesson

The `enable secret` is stored as a hash rather than as readable
plaintext.

The `service password-encryption` command protects supported plaintext
passwords in the displayed configuration using Cisco Type 7 obfuscation.
Type 7 is weak and reversible, so it should not be treated as strong
encryption.

The VTY configuration prevents remote terminal access through those
lines. SSH can be configured as a later networking security exercise.

## 3. Saving configurations

After completing security hardening, I saved the configurations.

**R1:**

``` cisco
copy running-config startup-config
```

The router returned:

``` text
Building configuration...
[OK]
```

**ISP:**

``` cisco
write
```

The router returned:

``` text
Building configuration...
[OK]
```

**SW1:**

``` cisco
copy running-config startup-config
```

The switch returned:

``` text
Building configuration...
[OK]
```

**Result:** All three devices successfully saved their running
configurations to startup configuration.

This is important because the running configuration is held in active
memory, while the startup configuration is used when the device
restarts.

## 4. Final connectivity verification

After restoring the deliberate faults and applying security
configurations, I tested the network again from PC1.

### PC1 IP configuration

Command:

``` cmd
ipconfig
```

Verified output:

| Setting         | Value           |
|-----------------|-----------------|
| IPv4 address    | 192.168.10.5    |
| Subnet mask     | 255.255.255.240 |
| Default gateway | 192.168.10.1    |

### Final connectivity tests

| Test                                    | Actual result        | Status |
|-----------------------------------------|----------------------|--------|
| PC1 → R1 (`192.168.10.1`)               | 4/4 successful       | PASS   |
| PC1 → PC2 (`192.168.10.4`)              | 4/4 successful       | PASS   |
| PC1 → ISP (`203.0.113.1`)               | 4/4 successful       | PASS   |
| PC1 → WebServer (`198.51.100.10`)       | 4/4 successful       | PASS   |
| PC1 → DNS name (`www.smalloffice.test`) | 4/4 successful       | PASS   |
| Traceroute to WebServer                 | Three hops completed | PASS   |

### Final traceroute

``` text
C:\> tracert 198.51.100.10

1   192.168.10.1
2   203.0.113.1
3   198.51.100.10

Trace complete.
```

**Result:** The office network continued to provide LAN communication,
routing, DNS resolution, and access to the simulated WebServer after
troubleshooting and security hardening.

## 5. What I learned on Day 5

- A disabled router interface can interrupt communication between the
  LAN and other networks.
- Two PCs connected to the same switch can still communicate locally
  when their router's LAN interface is disabled.
- An incorrect subnet mask does not always cause immediate communication
  failure.
- DNS resolution and IP connectivity are separate functions.
- A device can reach a server by IP address even when DNS is incorrectly
  configured.
- `enable secret` protects privileged EXEC access.
- Console passwords and `login` control console access.
- `service password-encryption` obfuscates supported plaintext passwords
  in the configuration.
- A warning banner communicates the authorized-access policy.
- `logging synchronous` makes console messages easier to read while
  entering commands.
- VTY lines control remote terminal access.
- Running configurations must be saved to startup configuration to
  preserve changes after a restart.
- Security configuration should not disrupt active network connections.

## 6. Day 5 checkpoint

**Status:** Core troubleshooting, security hardening, configuration
saving, and final connectivity verification completed successfully.

### Troubleshooting

- [x] Establish baseline connectivity.
- [x] Introduce Fault F1: shut down R1's LAN interface.
- [x] Identify the cause of F1.
- [x] Restore R1's LAN interface.
- [x] Introduce Fault F2: incorrect PC1 subnet mask.
- [x] Observe the effect of the incorrect subnet mask.
- [x] Restore PC1 to DHCP.
- [x] Introduce Fault F3: incorrect DNS server.
- [x] Verify that IP connectivity still works while DNS resolution
  fails.
- [x] Restore correct DNS configuration.
- [x] Verify connectivity after restoring the network.

### Security

- [x] Configure an enable secret on R1.
- [x] Configure an enable secret on ISP.
- [x] Configure an enable secret on SW1.
- [x] Configure console passwords and login requirements.
- [x] Configure warning banners.
- [x] Enable password encryption service.
- [x] Configure console logging synchronization.
- [x] Disable VTY remote access on all three devices.
- [x] Verify security configurations using `show running-config`.
- [x] Save R1, ISP, and SW1 startup configurations.

### Final verification

- [x] Verify PC1 IP configuration.
- [x] Test PC1-to-gateway communication.
- [x] Test PC1-to-PC2 communication.
- [x] Test PC1-to-ISP communication.
- [x] Test PC1-to-WebServer communication.
- [x] Test DNS name resolution.
- [x] Verify the three-hop traceroute.

**Suggested commit message:**

``` text
Complete Day 5: network troubleshooting and security hardening
```

------------------------------------------------------------------------

# Optional Extension: NAT/PAT

**Status: COMPLETE — PAT verified with the ISP's private-LAN return
route removed.**

NAT/PAT was completed as an optional extension after the core Day 5
tasks. The purpose was to allow multiple private office devices to share
R1's WAN interface address when communicating with the simulated
external network.

## 1. PAT configuration on R1

The following configuration was applied:

``` cisco
access-list 1 permit 192.168.10.0 0.0.0.15

interface gigabitEthernet 0/0
 ip nat inside
 exit

interface gigabitEthernet 0/1
 ip nat outside
 exit

ip nat inside source list 1 interface gigabitEthernet 0/1 overload
```

The ACL identifies the office LAN. R1's LAN interface is marked as the
NAT inside interface, and its ISP-facing interface is marked as the NAT
outside interface. The `overload` keyword enables PAT, allowing multiple
internal devices to share the WAN interface address.

## 2. Initial verification with the ISP return route present

The first tests were performed while the ISP still had its static route
to `192.168.10.0/28`.

Commands used on R1:

``` cisco
show ip nat translations
show ip nat statistics
```

The translation table showed traffic from both private clients being
translated to R1's WAN address, `203.0.113.2`. Examples included PC1's
DNS traffic and PC2's ICMP traffic.

This initial stage confirmed that the PAT configuration was creating
dynamic translations and that both PCs could reach the simulated
WebServer.

## 3. Test PAT without the ISP private-LAN return route

To test whether PAT removed the need for the ISP to know the private
office subnet, I removed the ISP's static return route:

``` cisco
ISP# configure terminal
ISP(config)# no ip route 192.168.10.0 255.255.255.240 203.0.113.2
ISP(config)# end
ISP# show ip route
```

The ISP routing table was inspected and confirmed that the route to
`192.168.10.0/28` was no longer present.

### PC1 verification

With the ISP return route removed, PC1 tested the external WebServer:

``` text
ping 203.0.113.1
ping 198.51.100.10
ping www.smalloffice.test
```

The first two tests initially had a timeout followed by successful
replies. The DNS-name test resolved `www.smalloffice.test` to
`198.51.100.10` and received four replies.

The initial timeout did not prevent successful subsequent communication.

### PC2 verification

PC2 then tested the WebServer:

``` text
C:\> ping 198.51.100.10

Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

**Result: PASS.** PC2 successfully reached the external WebServer with
no packet loss.

### NAT translation verification for PC2

Immediately after PC2's ping, R1 displayed these dynamic ICMP
translations:

``` text
Pro  Inside global       Inside local        Outside local       Outside global
icmp 203.0.113.2:10      192.168.10.4:10     198.51.100.10:10    198.51.100.10:10
icmp 203.0.113.2:11      192.168.10.4:11     198.51.100.10:11    198.51.100.10:11
icmp 203.0.113.2:12      192.168.10.4:12     198.51.100.10:12    198.51.100.10:12
icmp 203.0.113.2:9       192.168.10.4:9      198.51.100.10:9     198.51.100.10:9
```

This output confirms that PC2's inside-local address, `192.168.10.4`,
was translated to the inside-global address `203.0.113.2`. The ICMP
identifiers distinguish the individual echo traffic entries.

### NAT statistics and dynamic entry expiry

The subsequent `show ip nat statistics` output showed:

``` text
Total translations: 0 (0 static, 0 dynamic, 0 extended)

Outside Interfaces: GigabitEthernet0/1
Inside Interfaces: GigabitEthernet0/0

Hits: 9
Misses: 11
Expired translations: 11
```

The translation table had been inspected immediately after the ping,
while the statistics were checked afterward. Dynamic NAT entries can
expire after traffic becomes inactive. Therefore, an empty table in the
later statistics output does not contradict the translations that were
observed immediately after the test. The successful PC2 ping and its
captured translation entries are the key evidence that PAT worked.

## 4. What this experiment demonstrated

- PC1 (`192.168.10.5`) successfully reached the WebServer through PAT
  without the ISP private-LAN return route.
- PC2 (`192.168.10.4`) successfully reached the WebServer through PAT
  without the ISP private-LAN return route.
- Both clients used R1's WAN address, `203.0.113.2`, as their translated
  inside-global address.
- R1 maintained the translation information needed to distinguish client
  traffic.
- The ISP did not need a specific route to the private office subnet for
  these client-initiated connections.

PAT translates the private source address before the traffic leaves R1.
The external server therefore replies to R1's WAN address, and R1 uses
its translation state to forward the returning traffic to the correct
internal client.

## 5. NAT/PAT completion checklist

- [x] Configure NAT inside and outside interfaces.
- [x] Configure an ACL for the office subnet.
- [x] Configure PAT overload.
- [x] Generate traffic from PC1.
- [x] Generate traffic from PC2.
- [x] Inspect dynamic NAT translations.
- [x] Verify NAT operation while the ISP return route is present.
- [x] Remove the ISP static return route.
- [x] Verify PC1 can still reach the simulated WebServer.
- [x] Verify PC2 can still reach the simulated WebServer.
- [x] Confirm PC2's private address is translated to R1's WAN address.

**Conclusion:** The optional NAT/PAT extension is complete. Both office
PCs successfully accessed the simulated external WebServer without the
ISP maintaining a route to the private office LAN.

------------------------------------------------------------------------

# Overall Project Completion

- [x] Core networking project: Days 1–5 completed.
- [x] Optional NAT/PAT extension: completed and verified without the ISP
  private-LAN return route.
- [ ] Future improvement: Configure SSH-based secure remote device
  management.

------------------------------------------------------------------------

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
- [x] Troubleshoot multiple network connectivity problems.
- [x] Apply and verify basic router security configurations.
- [x] Apply and verify basic switch security configurations.
- [x] Save running configurations to startup configurations.
- [x] Verify end-to-end connectivity after troubleshooting and
  hardening.
- [x] Configure PAT and inspect NAT translations.
- [x] Verify both office PCs can reach the simulated WebServer without
  the ISP's private-LAN return route.
