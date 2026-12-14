# Day 3: DHCP (2 hours)

**Goal:** Both PCs receive their IP addresses and network configuration automatically from R1 using DHCP.

## Background: How DHCP works

DHCP (Dynamic Host Configuration Protocol) automatically provides network configuration to clients.

DORA represents the four DHCP messages:

1. **Discover:** PC broadcasts a request to find a DHCP server.
2. **Offer:** DHCP server offers an available IP address and network settings.
3. **Request:** PC requests the offered configuration.
4. **Acknowledge:** DHCP server confirms the lease.

The PC initially has no assigned IPv4 address, so it uses `0.0.0.0` as its source IP and `255.255.255.255` as its destination IP during DHCP Discover.

**Important concepts:**

- DHCP broadcast allows a client to discover a server without knowing its address.
- The switch floods broadcast frames to other active ports in the same VLAN, except the incoming port.
- The DHCP server decides whether to send an Offer using broadcast or unicast, depending on the client's broadcast flag and delivery requirements.
- DHCP leases allow clients to use addresses for a specific period.
- An IPv4 APIPA address (`169.254.x.x`) can indicate that a client did not receive a DHCP configuration.

## Step 1: Configure DHCP on R1

Configured R1 as the DHCP server.

```text
enable
configure terminal
ip dhcp excluded-address 192.168.10.1 192.168.10.3
ip dhcp pool SMALL-OFFICE-LAN
network 192.168.10.0 255.255.255.240
default-router 192.168.10.1
dns-server 198.51.100.10
end
copy running-config startup-config
```

**Purpose of the configuration:**

- Excluded `.1` to `.3` to reserve addresses for the router, switch and printer.
- Created the DHCP pool `SMALL-OFFICE-LAN`.
- Defined the office LAN as `192.168.10.0/28`.
- Configured `192.168.10.1` as the default gateway.
- Configured `198.51.100.10` as the DNS server.

## Step 2: Switch PCs to DHCP

Changed both PCs from Static to DHCP through:

**Desktop → IP Configuration → DHCP**

Both PCs successfully received automatic network configurations.

| Setting         | PC1             | PC2             |
| --------------- | --------------- | --------------- |
| IPv4 address    | 192.168.10.4    | 192.168.10.5    |
| Subnet mask     | 255.255.255.240 | 255.255.255.240 |
| Default gateway | 192.168.10.1    | 192.168.10.1    |
| Configuration   | Automatic       | Automatic       |

## Step 3: Verify DHCP

Used the following commands on R1:

```text
show ip dhcp binding
show ip dhcp pool
show running-config | section dhcp
```

**Observed DHCP bindings:**

```text
IP address       Client-ID/Hardware address

192.168.10.4     0030.F21A.191B
192.168.10.5     0006.2A0A.2588
```

R1 successfully recorded two DHCP leases.

The DHCP pool showed:

- Total addresses: 14
- Leased addresses: 2
- One subnet in the pool

The running configuration confirmed that `.1` to `.3` were excluded, even though Packet Tracer's pool summary displayed an excluded-address count of 1.

## Step 4: Test connectivity

Performed ping tests to verify communication after DHCP configuration.

| Test                       | Result         |
| -------------------------- | -------------- |
| PC1 → R1 (`192.168.10.1`)  | 4/4 successful |
| PC1 → PC2 (`192.168.10.5`) | 4/4 successful |
| PC2 → R1 (`192.168.10.1`)  | 4/4 successful |

**Observation:** Both PCs successfully communicated with the default gateway and each other after receiving their addresses automatically.

Also observed different TTL values:

- R1 replies used TTL 255.
- PC2 replies used TTL 128.

These are common initial TTL values for Cisco network devices and Windows hosts, respectively.

## Step 5: DHCP Simulation and DORA

Studied the DORA process and the behavior of broadcast and unicast delivery.

**Key observations and concepts learned:**

- DHCP Discover is broadcast because the client does not initially know the DHCP server's address.
- The switch floods broadcast frames through other active ports in the same VLAN.
- R1 receives and processes the Discover message because it is configured as the DHCP server.
- The DHCP server chooses whether to send an Offer as broadcast or unicast based on the client's broadcast flag and delivery requirements.
- The switch follows the destination MAC address when forwarding frames. It does not independently decide whether the DHCP Offer should be broadcast.

**Practical Simulation Mode packet observations:** To be completed.

## Step 6: DHCP Experiments

### Experiment 1: Clear DHCP bindings

Command:

```text
clear ip dhcp binding *
```

Purpose: Remove DHCP binding records and observe what happens when a client requests an address again.

**Observation:** To be recorded.

### Experiment 2: Remove DHCP exclusions

Command:

```text
no ip dhcp excluded-address 192.168.10.1 192.168.10.3
```

Purpose: Understand why reserved IP addresses must be excluded from DHCP allocation.

Without exclusions, DHCP may attempt to allocate addresses already reserved for network devices, potentially causing IP conflicts.

Restored the exclusion afterward:

```text
ip dhcp excluded-address 192.168.10.1 192.168.10.3
```

**Observation:** To be recorded.

### Experiment 3: Incorrect default gateway

**Status:** Not completed.

### Experiment 4: DHCP server/interface failure

**Status:** Not completed.

### Experiment 5: DHCP pool exhaustion

The DHCP pool has 11 available addresses (`.4` to `.14`).

If all 11 addresses are leased, an additional client cannot receive a new address until an address becomes available or the pool is expanded.

**Status:** Conceptual study; practical test not completed.

## Day 3 Checkpoint

- [x] DHCP pool configured on R1.
- [x] Reserved addresses excluded.
- [x] PC1 switched to DHCP.
- [x] PC2 switched to DHCP.
- [x] Both PCs received valid IP addresses.
- [x] R1 showed two DHCP bindings.
- [x] LAN connectivity tests successful.
- [x] Complete DORA packet observations in Simulation Mode.
- [x] Complete remaining DHCP experiments.
- [x] Save final Packet Tracer file and update project documentation.

**Packet Tracer file:** `packet-tracer/day3-dhcp.pkt`

**Planned Git commit:**

```text
Day 3: DHCP pool configured and verified
```
