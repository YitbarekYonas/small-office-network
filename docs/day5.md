# Day 5: Break it, fix it, harden it, document it (2 hours)

**Goal:** prove you can troubleshoot, then finish a portfolio-ready write-up.

### Troubleshooting method (use it every time)

1. Check Layer 1: link lights, `show ip interface brief`.
2. Check Layer 2/3 on the PC: `ipconfig`.
3. Ping outward in steps: self, gateway, next hop, far host.
4. The first failing step tells you where to look.

### Fault F1: shut down the LAN gateway interface (15 min)

```
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# shutdown
```

Symptom: PCs cannot ping 192.168.10.1; `show ip interface brief` says `administratively down`.
Fix: `no shutdown`.

### Fault F2: wrong gateway in the DHCP pool (20 min)

```
R1(config)# ip dhcp pool SMALL-OFFICE-LAN
R1(dhcp-config)# default-router 192.168.10.9
```

On a PC: `ipconfig /release`, then `/renew`. Symptom: the PC gets an address and can ping other PCs but not the gateway or anything beyond. `ipconfig` shows the wrong gateway.
Fix: set `default-router 192.168.10.1`, renew the PC.

### Fault F3: remove the ISP return route (20 min)

```
ISP(config)# no ip route 192.168.10.0 255.255.255.240 203.0.113.2
```

Symptom: PCs cannot ping 198.51.100.10 or 203.0.113.1, but R1 can ping both. This is the signature of a missing return path.
Fix: re-add the route.

For each fault, fill in the table in `lab-notes.md`.

### Hardening (15 min)

Add to R1 and SW1 (the lab-only values are in `configs/`):

```
Router(config)# service password-encryption
Router(config)# enable secret <lab-only-password>
Router(config)# banner motd #Authorised access only#
Router(config)# line console 0
Router(config-line)# password <lab-only-console-password>
Router(config-line)# login
Router(config-line)# logging synchronous
```

**Why:** an unprotected privileged mode lets anyone with console access change the network. Use throwaway passwords in the lab and never commit real ones.

### Optional extension: NAT (20 min, Phase 10 preview)

This makes the lab realistic: the ISP no longer needs a route to your private LAN.

```
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# ip nat inside
R1(config-if)# interface gigabitEthernet 0/1
R1(config-if)# ip nat outside
R1(config-if)# exit
R1(config)# access-list 1 permit 192.168.10.0 0.0.0.15
R1(config)# ip nat inside source list 1 interface gigabitEthernet 0/1 overload
```

Then remove the ISP return route and test: `ping 198.51.100.10` from a PC still works, because the ISP now sees traffic coming from 203.0.113.2. Check with `show ip nat translations`. Note the wildcard mask 0.0.0.15 is the inverse of 255.255.255.240.

### Documentation (30 min)

1. Export the final topology as `design/topology.png`.
2. Save every final config in `configs/`, and the final `.pkt` in `packet-tracer/`.
3. Fill in the Actual and Pass/Fail columns of `tests/test-plan.md`.
4. Finish `lab-notes.md` and tick the README checklist.
5. Add a short "What I would improve" section: VLANs for staff and guests, a Wi-Fi access point, an ACL, SSH instead of console-only management, a second ISP link.

**Checkpoint Day 5:** you can fix F1, F2 and F3 from the symptoms alone, without looking at the answers.

**Commit:** `Day 5: faults, hardening, final documentation`

---

## What this project connects to in your roadmap

| Project part | Taught properly in |
|---|---|
| Subnetting /28 and /30 | Phase 3 |
| Switch and interface commands | Phase 5 |
| Default route and routing table | Phase 8 |
| DHCP and NAT | Phase 10 |
| ACLs and hardening | Phase 11 |

When you reach each phase, come back to this project and improve it. That is how a first project grows into a portfolio piece.

