# Small Office Network

A practical network engineering project for a two-person bookkeeping practice moving into a converted shop with a fibre connection and no existing network.

**Tool:** Cisco Packet Tracer
**Status:** Day 1, Day 2, Day 3, and Day 4 completed.

---

## 1. The Brief

Build a small office network that provides:

- 1 router
- 1 switch
- 2 staff PCs
- 1 simulated ISP router
- 1 simulated WebServer
- Automatic IP addressing using DHCP (Day 3)
- Routing to the simulated internet (Day 4)

The project starts with static addressing to verify the LAN before introducing DHCP and routing.

## 2. Why This Project Matters

Every larger network design builds on these fundamentals.

Understanding gateways, subnetting, switching, routing, DHCP, and connectivity troubleshooting is essential for designing and maintaining reliable networks.

## 3. Network Topology

The following image shows the network topology designed using Cisco Packet Tracer.



## 4. Addressing Summary

| Segment            | Subnet            | Notes                               |
| ------------------ | ----------------- | ----------------------------------- |
| Office LAN         | `192.168.10.0/28` | 14 usable hosts; R1 gateway at `.1` |
| R1 to ISP link     | `203.0.113.0/30`  | ISP `.1`, R1 `.2`                   |
| Simulated internet | `198.51.100.0/24` | ISP `.1`, WebServer `.10`           |

### Office LAN Address Plan

| Device    | IP address     | Purpose                  |
| --------- | -------------- | ------------------------ |
| R1        | `192.168.10.1` | Default gateway          |
| SW1       | `192.168.10.2` | Reserved for management  |
| Printer   | `192.168.10.3` | Reserved                 |
| DHCP pool | `.4 – .14`     | Dynamic client addresses |
| PC1       | `192.168.10.4` | Current DHCP lease       |
| PC2       | `192.168.10.5` | Current DHCP lease       |

**DHCP exclusions:** `.1`, `.2`, and `.3` are reserved and must not be assigned dynamically.

**DHCP configuration on R1:**

- Pool name: `SMALL-OFFICE-LAN`
- Network: `192.168.10.0/28`
- Default gateway: `192.168.10.1`
- DNS server: `198.51.100.10`

Both PCs successfully received DHCP addresses, and R1 displayed two active DHCP bindings.

**Full subnet reasoning:** `design/addressing-plan.md`.

## 5. Skills Practised

- IPv4 addressing and subnetting (`/28` and `/30`)
- Network topology design
- Ethernet cable selection
- Switch and router configuration
- Router interface configuration using `no shutdown`
- Static IP addressing
- Default gateway configuration
- Routing table interpretation
- Basic connectivity testing using `ping`
- Troubleshooting subnet mask and routing problems
- DHCP configuration and address exclusions
- DHCP client addressing and lease verification
- Understanding the DHCP DORA process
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
    └── day3-dhcp.pkt
```

## 7. How to Reproduce

1. Open the relevant `.pkt` file in Cisco Packet Tracer.
2. Inspect the topology and device connections.
3. Use the configuration files in `configs/` to configure the devices.
4. Run the tests documented in `tests/test-plan.md`.
5. Compare your results with the recorded lab notes.

## 8. Known Simplification

A real fibre internet connection normally requires NAT when the office uses private IPv4 addresses.

This lab uses documentation-only IP ranges and a simulated ISP. Instead of implementing NAT initially, the ISP router will use a static return route to the office LAN.

NAT will be explored as an optional extension on Day 5.

## 9. Security Note

No real passwords or private information are stored in this repository.

Any passwords included in device configurations are lab-only placeholders.

## 10. Progress Checklist

- [x] Day 1: Setup, planning, topology built and cabled.
- [x] Day 2: Interfaces configured, static addressing tested, LAN connectivity verified, deliberate subnet mask fault tested and corrected.
- [x] Day 3: DHCP configured on R1; both PCs received automatic IP addresses; DHCP bindings and LAN connectivity verified.
  - [x] Inspect DORA packet exchanges in Simulation Mode.
  - [x] Complete remaining DHCP experiments.
- [x] Day 4: Default route and return route configured; end-to-end connectivity tested; traceroute verified; HTTP and DNS access tested successfully.
- [ ] Day 5: Network faults investigated, basic security hardening completed, documentation finalized.
- [ ] Optional: NAT extension.

---

**Project approach:** Build, test, understand, document, and verify each stage before moving to the next.
