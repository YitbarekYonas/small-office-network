# Small Office Network

A minimal, working network for a two-person bookkeeping practice moving into a converted shop with a fibre line and no network.

**Tool:** Cisco Packet Tracer (free). **Status:** see the checklist at the bottom.

## 1. The brief

Give the client the smallest network that works:

- 1 router, 1 switch, 2 staff PCs
- Addresses handed out automatically (DHCP)
- A route to the internet (default route)

## 2. Why this project matters

Every larger design is this one repeated. Getting a gateway, a subnet and a default route right for a client who just wants their PCs online is what makes the next twenty projects readable.

## 3. Topology

```
 PC1 ---Fa0/1--+
               |
              SW1 --Fa0/24---Gi0/0-- R1 --Gi0/1---Gi0/0-- ISP --Gi0/1---Fa0-- WebServer
               |
 PC2 ---Fa0/2--+

 |<----- Small Office LAN ----->|<-- ISP link -->|<--- simulated internet --->|
        192.168.10.0/28            203.0.113.0/30        198.51.100.0/24
```

## 4. Addressing summary

| Segment | Subnet | Notes |
|---|---|---|
| Office LAN | 192.168.10.0/28 | 14 usable hosts, router at .1 |
| R1 to ISP link | 203.0.113.0/30 | ISP .1, R1 .2 |
| Simulated internet | 198.51.100.0/24 | ISP .1, WebServer .10 |

DHCP pool: 192.168.10.4 to 192.168.10.14. Excluded: .1 (router), .2 (switch, reserved), .3 (printer, reserved).
Full reasoning: `design/addressing-plan.md`.

## 5. Skills practised

Static addressing, default route, DHCP, switching, subnetting (/28 and /30), router interface configuration, end-to-end testing, fault finding, documentation.

## 6. Repository layout

```
README.md
lab-notes.md               what I did, what broke, what I fixed
design/addressing-plan.md  subnet reasoning and IP table
design/topology.png        export from draw.io or Packet Tracer
configs/R1.txt  ISP.txt  SW1.txt
tests/test-plan.md         acceptance tests with results
docs/day1.md ... day5.md   the build, one day at a time
packet-tracer/             .pkt file for each day
```

## 7. How to reproduce

1. Open the final `.pkt` file in Packet Tracer, or build the topology from section 3.
2. Paste each file from `configs/` into the matching device CLI.
3. Run the tests in `tests/test-plan.md`.

## 8. Known simplification

A real fibre line would use NAT because private addresses are not routable on the internet. This lab gives the ISP router a static return route to the LAN instead. NAT is added as an extension on Day 5.

## 9. Security note

No real passwords or private information are stored here. Passwords in the configs are lab-only placeholders.

## 10. Progress checklist

- [ ] Day 1 Setup, plan, topology built and cabled
- [ ] Day 2 Interfaces configured, static addressing tested
- [ ] Day 3 DHCP working on both PCs
- [ ] Day 4 Default route and return route working, all acceptance tests pass
- [ ] Day 5 Faults found and fixed, hardening done, documentation finished
- [ ] Optional: NAT extension
