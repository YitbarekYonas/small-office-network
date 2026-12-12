# Day 3: DHCP (2 hours)

**Goal:** both PCs receive addresses automatically.

### Background (15 min): how DHCP works

DORA: **D**iscover (broadcast from the PC), **O**ffer (server proposes an address), **R**equest (PC asks for it), **A**cknowledge (server confirms). The PC has no address at the start, so it broadcasts. The router must have an address in the same subnet, which is why Day 2 came first.

### Step 1 (20 min): Configure the exclusions and pool on R1

```
R1# configure terminal
R1(config)# ip dhcp excluded-address 192.168.10.1 192.168.10.3
R1(config)# ip dhcp pool SMALL-OFFICE-LAN
R1(dhcp-config)# network 192.168.10.0 255.255.255.240
R1(dhcp-config)# default-router 192.168.10.1
R1(dhcp-config)# dns-server 198.51.100.10
R1(dhcp-config)# end
R1# copy running-config startup-config
```

**Why the exclusion comes first:** it stops the router handing out .1 to .3 to a PC, which would cause a duplicate address.

### Step 2 (10 min): Switch the PCs to DHCP

PC1 and PC2: **Desktop, IP Configuration, DHCP**. Wait a few seconds.

### Step 3 (20 min): Verify

- `ipconfig` on each PC: address in .4 to .14, mask 255.255.255.240, gateway 192.168.10.1, DNS 198.51.100.10.
- On R1: `show ip dhcp binding` (two entries with MAC addresses) and `show ip dhcp pool` (shows the range and leases).
- PC1 pings PC2 and the gateway.

### Step 4 (30 min): Watch DORA

In Packet Tracer, switch to **Simulation** mode, filter events to DHCP, release and renew on PC1 (`ipconfig /release`, `ipconfig /renew`), and step through. Write the four messages in your notes, with which device sent each one.

### Step 5 (15 min): Experiments

1. `clear ip dhcp binding *` on R1, then renew on a PC. What changes?
2. Remove the exclusion and observe what could go wrong. Restore it.
3. Shrink the pool conceptually: what happens when 11 addresses are used and a 12th device joins?

**Checkpoint Day 3:** both PCs show addresses from the pool, R1 shows two bindings.

**Commit:** `Day 3: DHCP pool configured and verified`
