# Small Office Network

A practical network engineering project for a two-person bookkeeping practice moving into a converted shop with a fibre connection and no existing network.

**Tool:** Cisco Packet Tracer  
**Status:** Core project Days 1–5 completed. Optional NAT/PAT extension completed.

---

## 1. The Brief

Build a small office network that provides:

- 1 router
- 1 switch
- 2 staff PCs
- 1 simulated ISP router
- 1 simulated WebServer
- Automatic IP addressing using DHCP
- Routing to a simulated external network
- DNS and HTTP services
- Basic network troubleshooting and security hardening
- Network Address Translation (NAT) with Port Address Translation (PAT)

The project starts with static addressing to verify the LAN before introducing DHCP, routing, and additional network services.

## 2. Why This Project Matters

Every larger network design builds on these fundamentals.

Understanding gateways, subnetting, switching, routing, DHCP, DNS, and connectivity troubleshooting is essential for designing and maintaining reliable networks.

This project also provides practical experience with fault diagnosis, router and switch security configuration, NAT/PAT, and documenting network changes.

## 3. Network Topology

The following image shows the network topology designed using Cisco Packet Tracer.

![Small Office Network Topology](./design/topology.png)

The office PCs connect to SW1, which connects to R1. R1 provides the office gateway and connects to the simulated ISP. The ISP provides access to the simulated external network and WebServer.

## 4. Addressing Summary

| Segment | Subnet | Notes |
|---|---|---|
| Office LAN | `192.168.10.0/28` | 14 usable hosts; R1 gateway at `.1` |
| R1 to ISP link | `203.0.113.0/30` | ISP `.1`, R1 `.2` |
| Simulated external network | `198.51.100.0/24` | ISP `.1`, WebServer `.10` |

### Office LAN Address Plan

| Device | IP address | Purpose |
|---|---|---|
| R1 | `192.168.10.1` | Default gateway |
| SW1 | `192.168.10.2` | Reserved for management |
| Printer | `192.168.10.3` | Reserved |
| DHCP pool | `.4 – .14` | Dynamic client addresses |
| PC1 | `192.168.10.5` | Current DHCP lease |
| PC2 | `192.168.10.4` | Current DHCP lease |

**DHCP exclusions:** `.1`, `.2`, and `.3` are reserved and must not be assigned dynamically.

### DHCP Configuration on R1

- Pool name: `SMALL-OFFICE-LAN`
- Network: `192.168.10.0/28`
- Default gateway: `192.168.10.1`
- DNS server: `198.51.100.10`

Both PCs successfully received DHCP addresses, and R1 displayed two DHCP bindings.

### Routing Configuration

The original routing design uses a default route on R1 pointing to the ISP:

```cisco
ip route 0.0.0.0 0.0.0.0 203.0.113.1
```

The original ISP configuration also included a static return route to the office LAN:

```cisco
ip route 192.168.10.0 255.255.255.240 203.0.113.2
```

These routes allow traffic to travel from the office toward the simulated external network and allow return traffic to reach the office PCs when NAT is not being used.

The optional PAT extension was subsequently tested without the ISP's static return route.

### DNS Configuration

The simulated WebServer provides DNS resolution for:

| Field | Value |
|---|---|
| Domain name | `www.smalloffice.test` |
| Record type | A Record |
| Address | `198.51.100.10` |

The domain was successfully resolved from PC1 using:

```text
ping www.smalloffice.test
```

**Full subnet reasoning:** `design/addressing-plan.md`.

## 5. Skills Practised

### Network Design and Addressing

- IPv4 addressing and subnetting (`/28`, `/30`, and `/24`)
- Network topology design
- Ethernet cable selection
- Private and documentation IP address ranges
- Default gateway planning

### Device Configuration

- Switch and router configuration
- Router interface configuration using `no shutdown`
- Static IP addressing
- DHCP configuration and address exclusions
- DHCP client addressing and lease verification
- Default route and static return route configuration
- DNS and HTTP service configuration
- NAT and PAT configuration

### Troubleshooting and Verification

- Connectivity testing using `ping`
- Path verification using `tracert`
- Routing table interpretation
- DHCP DORA process inspection
- Troubleshooting interface, subnet mask, and DNS problems
- Fault injection and recovery
- NAT/PAT translation verification
- Testing connectivity with and without an ISP return route

### Network Security and Documentation

- Enable secret configuration
- Console password protection
- Login warning banners
- Password obfuscation using `service password-encryption`
- Disabling unused remote VTY access
- Saving device configurations
- Network documentation and Git version control

## 6. Repository Layout

```text
small-office-network/
├── README.md
├── lab-notes.md
├── design/
│   ├── addressing-plan.md
│   └── topology.png
├── configs/
│   ├── R1.txt
│   ├── ISP.txt
│   └── SW1.txt
├── tests/
│   └── test-plan.md
├── docs/
│   ├── day1.md
│   ├── day2.md
│   ├── day3.md
│   ├── day4.md
│   └── day5.md
└── packet-tracer/
    ├── day1-topology.pkt
    ├── day2-lan.pkt
    ├── day3-dhcp.pkt
    ├── day4-routing.pkt
    └── day5-security-complete.pkt
```

The filenames above describe the intended repository structure. Update them if your actual saved files use different names.

## 7. How to Reproduce

1. Open the relevant `.pkt` file in Cisco Packet Tracer.
2. Inspect the topology and device connections.
3. Use the configuration files in `configs/` to configure the devices.
4. Run the tests documented in `tests/test-plan.md`.
5. Compare your results with the recorded lab notes.
6. Review the fault-injection exercises and security configurations.
7. Inspect the NAT/PAT configuration and repeat the optional extension experiment.

## 8. NAT/PAT Extension

A real office network using private IPv4 addresses normally uses Network Address Translation (NAT) to communicate with external networks.

The original version of this lab used a static return route on the ISP router to allow external traffic to reach the private office LAN.

As an optional extension, NAT overload, also known as Port Address Translation (PAT), was configured on R1.

### PAT Configuration on R1

```cisco
access-list 1 permit 192.168.10.0 0.0.0.15

interface gigabitEthernet 0/0
 ip nat inside

interface gigabitEthernet 0/1
 ip nat outside

ip nat inside source list 1 interface gigabitEthernet 0/1 overload
```

This configuration identifies the office LAN as the inside network and the WAN interface as the outside network. PAT allows multiple internal devices to share R1's WAN address, using different transport ports or ICMP identifiers to distinguish their traffic.

### PAT Verification

The extension was tested with the ISP's static return route removed:

```cisco
no ip route 192.168.10.0 255.255.255.240 203.0.113.2
```

The ISP routing table was checked to confirm that the private office LAN route was no longer present.

Both office PCs were then tested against the simulated WebServer.

| Test | Source device | Destination | Result |
|---|---|---|---|
| External connectivity | PC1 (`192.168.10.5`) | `198.51.100.10` | PASS |
| External connectivity | PC2 (`192.168.10.4`) | `198.51.100.10` | PASS |
| DNS-based connectivity | PC1 | `www.smalloffice.test` | PASS |
| PAT translation inspection | PC2 | `198.51.100.10` | PASS |

PC2's NAT translation table showed entries such as:

| Inside global | Inside local | Outside global |
|---|---|---|
| `203.0.113.2:9` | `192.168.10.4:9` | `198.51.100.10:9` |
| `203.0.113.2:10` | `192.168.10.4:10` | `198.51.100.10:10` |
| `203.0.113.2:11` | `192.168.10.4:11` | `198.51.100.10:11` |
| `203.0.113.2:12` | `192.168.10.4:12` | `198.51.100.10:12` |

The table demonstrated that PC2's private address was translated to R1's WAN address. The ICMP identifiers allowed the translations to be distinguished.

PC2's final ping test received all four replies, with 0% packet loss.

Dynamic NAT translations are temporary. They can disappear after inactivity, so an empty translation table inspected after traffic has stopped does not necessarily indicate a configuration failure.

**Conclusion:** Both PCs successfully accessed the simulated external WebServer through PAT without requiring the ISP to maintain a route to the private office LAN.

## 9. Security Note

Basic security hardening was applied to R1, ISP, and SW1.

The configuration includes:

- Enable secret protection.
- Console password protection.
- Login warning banners.
- Password obfuscation using `service password-encryption`.
- Disabled VTY remote access.

The enable secret is stored in a hashed form. The Type 7 obfuscation provided by `service password-encryption` is reversible and should not be considered strong encryption.

SSH-based remote management is a possible future improvement.

No real passwords or private information should be stored in this repository. The passwords used during the lab are demonstration credentials only. Replace or remove them before sharing configuration files publicly.

## 10. Progress Checklist

- [x] Day 1: Setup, planning, topology built and cabled.
- [x] Day 2: Interfaces configured, static addressing tested, LAN connectivity verified, and deliberate subnet mask fault tested and corrected.
- [x] Day 3: DHCP configured on R1; both PCs received automatic IP addresses; DHCP bindings and LAN connectivity verified.
  - [x] Inspect DORA packet exchanges in Simulation Mode.
  - [x] Complete remaining DHCP experiments.
- [x] Day 4: Default route and return route configured; end-to-end connectivity tested; traceroute verified; HTTP and DNS access tested successfully.
- [x] Day 5: Network fault-injection exercises completed; basic security hardening applied to R1, ISP, and SW1; configurations saved; final connectivity verified.
- [x] Documentation: Lab notes and test plan updated.
- [x] Optional NAT/PAT: Configuration applied and verified.
- [x] Optional NAT/PAT: Both PCs successfully accessed the simulated WebServer without the ISP's static return route.
- [ ] Future improvement: Configure SSH-based secure remote device management.

---

**Project approach:** Build, test, understand, document, and verify each stage before moving to the next.