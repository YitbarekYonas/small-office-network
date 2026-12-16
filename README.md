# Small Office Network

A practical network engineering project for a two-person bookkeeping practice moving into a converted shop with a fibre connection and no existing network.

**Tool:** Cisco Packet Tracer  
**Status:** Core project Days 1–5 completed. Optional NAT/PAT extension partially completed.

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

The project starts with static addressing to verify the LAN before introducing DHCP, routing, and additional network services.

## 2. Why This Project Matters

Every larger network design builds on these fundamentals.

Understanding gateways, subnetting, switching, routing, DHCP, DNS, and connectivity troubleshooting is essential for designing and maintaining reliable networks.

This project also provides practical experience with fault diagnosis, router and switch security configuration, and documenting network changes.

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

Both PCs successfully received DHCP addresses, and R1 displayed two active DHCP bindings.

### Routing Configuration

R1 uses a default route pointing to the ISP:

```cisco
ip route 0.0.0.0 0.0.0.0 203.0.113.1
```

The ISP uses a static return route to reach the office LAN:

```cisco
ip route 192.168.10.0 255.255.255.240 203.0.113.2
```

These routes allow traffic to travel from the office toward the simulated external network and allow return traffic to reach the office PCs.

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

### Troubleshooting and Verification

- Connectivity testing using `ping`
- Path verification using `tracert`
- Routing table interpretation
- DHCP DORA process inspection
- Troubleshooting interface, subnet mask, and DNS problems
- Fault injection and recovery
- NAT/PAT configuration and translation verification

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

## 7. How to Reproduce

1. Open the relevant `.pkt` file in Cisco Packet Tracer.
2. Inspect the topology and device connections.
3. Use the configuration files in `configs/` to configure the devices.
4. Run the tests documented in `tests/test-plan.md`.
5. Compare your results with the recorded lab notes.
6. Review the fault-injection exercises and security configurations.
7. Inspect the NAT/PAT configuration if you want to explore the optional extension.

## 8. Known Simplifications and NAT/PAT Extension

A real office network using private IPv4 addresses normally requires Network Address Translation (NAT) to communicate with public networks.

This lab initially uses documentation-only IP ranges and a simulated ISP. Instead of implementing NAT at the beginning, the ISP router uses a static return route to the office LAN.

As an optional extension, NAT overload (PAT) was configured on R1:

```cisco
access-list 1 permit 192.168.10.0 0.0.0.15

interface gigabitEthernet 0/0
 ip nat inside

interface gigabitEthernet 0/1
 ip nat outside

ip nat inside source list 1 interface gigabitEthernet 0/1 overload
```

Initial tests confirmed that both PCs could reach the simulated WebServer through PAT. Dynamic translations showed both private client addresses using R1's WAN address, `203.0.113.2`.

**Remaining experiment:** Test PAT after removing the ISP's static return route to the private office LAN. This experiment has not yet been completed.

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
- [x] Optional NAT/PAT: Configuration applied and initial client connectivity and translation tests passed.
- [ ] Optional NAT/PAT: Remove ISP static return route and verify PAT operation without it.
- [ ] Future improvement: Configure SSH-based secure remote device management.

---

**Project approach:** Build, test, understand, document, and verify each stage before moving to the next.