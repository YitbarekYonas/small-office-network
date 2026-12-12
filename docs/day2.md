# Day 2: Configure the interfaces and prove the LAN works (2 hours)

**Goal:** name the devices, configure every interface, assign static addresses to the PCs, and prove the LAN works. Internet access comes on Day 4.

**Starting point:** your Day 1 topology, fully cabled with red links on the routers.

| Time | Task |
|---|---|
| 15 min | Configure SW1 |
| 25 min | Configure R1 and ISP interfaces |
| 10 min | Configure WebServer |
| 20 min | Static addressing on the PCs |
| 25 min | Verify and test |
| 15 min | One deliberate mistake |
| 10 min | Save, notes, commit |

---

## Step 1: Configure SW1 (15 min)

Open SW1 and use the CLI tab.

```
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW1
SW1(config)# no ip domain-lookup
SW1(config)# interface fastEthernet 0/1
SW1(config-if)# description PC1
SW1(config-if)# interface fastEthernet 0/2
SW1(config-if)# description PC2
SW1(config-if)# interface fastEthernet 0/24
SW1(config-if)# description Uplink to R1 Gi0/0
SW1(config-if)# end
SW1# copy running-config startup-config
```

**Why:**
- `hostname` makes it obvious which device you are on.
- `no ip domain-lookup` stops the switch from freezing while it tries to look up a mistyped command as a hostname.
- `description` is documentation that shows up in `show interfaces status`.
- `copy running-config startup-config` saves your work so a reboot does not erase it.

A switch needs no IP address to switch frames. That is why it has no addressing yet.

## Step 2: Configure R1 (15 min)

```
Router> enable
Router# configure terminal
Router(config)# hostname R1
R1(config)# no ip domain-lookup
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# description LAN to SW1 Fa0/24
R1(config-if)# ip address 192.168.10.1 255.255.255.240
R1(config-if)# no shutdown
R1(config-if)# interface gigabitEthernet 0/1
R1(config-if)# description Link to ISP Gi0/0
R1(config-if)# ip address 203.0.113.2 255.255.255.252
R1(config-if)# no shutdown
R1(config-if)# end
R1# copy running-config startup-config
```

**Why `no shutdown`:** router interfaces are administratively down by default. Until you run it, the link stays red and the interface cannot carry traffic.

## Step 3: Configure ISP (10 min)

```
Router> enable
Router# configure terminal
Router(config)# hostname ISP
ISP(config)# no ip domain-lookup
ISP(config)# interface gigabitEthernet 0/0
ISP(config-if)# description Link to R1 Gi0/1
ISP(config-if)# ip address 203.0.113.1 255.255.255.252
ISP(config-if)# no shutdown
ISP(config-if)# interface gigabitEthernet 0/1
ISP(config-if)# description Simulated internet
ISP(config-if)# ip address 198.51.100.1 255.255.255.0
ISP(config-if)# no shutdown
ISP(config-if)# end
ISP# copy running-config startup-config
```

## Step 4: Configure WebServer (10 min)

Click WebServer. In the **Config** tab:
- Under **FastEthernet0**: IP address 198.51.100.10, subnet mask 255.255.255.0.
- Under **Settings** (Global): default gateway 198.51.100.1.

## Step 5: Static addressing on the PCs (20 min)

On each PC: **Desktop, IP Configuration, Static**.

| Setting | PC1 | PC2 |
|---|---|---|
| IP address | 192.168.10.5 | 192.168.10.6 |
| Subnet mask | 255.255.255.240 | 255.255.255.240 |
| Default gateway | 192.168.10.1 | 192.168.10.1 |
| DNS server | 198.51.100.10 | 198.51.100.10 |

**Why static first:** this is the Static Addressing skill. You set all four values by hand, so you understand each one before DHCP fills them in for you on Day 3.

## Step 6: Verify (25 min)

On R1 run `show ip interface brief`. Expected:

```
Interface              IP-Address      OK? Method Status   Protocol
GigabitEthernet0/0     192.168.10.1    YES manual up       up
GigabitEthernet0/1     203.0.113.2     YES manual up       up
```

Now test from PC1's **Command Prompt**:

| Command | Expected |
|---|---|
| `ping 192.168.10.1` (gateway) | Success |
| `ping 192.168.10.6` (PC2) | Success. The first packet may time out while ARP learns the MAC address, which is normal |
| `ping 203.0.113.1` (ISP) | **Fails.** R1 forwards the request over the connected link, so it reaches the ISP, but the ISP has no route back to 192.168.10.0/28. Write down your own explanation, then check it on Day 4 |
| `ping 198.51.100.10` (server) | **Fails**, because R1 has no default route yet |

On R1: `ping 203.0.113.1` should succeed, because that link is directly connected.

Optional: on SW1 run `show mac address-table` after the pings and find the MACs of PC1, PC2 and R1.

## Step 7: One deliberate mistake (15 min)

Change PC1's mask to 255.255.255.0 and ping 192.168.10.1 and 192.168.10.6. Record what happens, then fix it. This teaches you what a wrong mask looks like, since the symptom is often "some pings work, some do not".

## Step 8: Save and commit (10 min)

1. Save as `packet-tracer/day2-lan.pkt`.
2. Copy the configs of SW1, R1 and ISP into `configs/` (use `show running-config`).
3. Add your Day 2 notes to `lab-notes.md`.
4. Tick Day 2 in the README.

```
git add .
git commit -m "Day 2: interfaces up, static addressing tested"
```

---

## Checkpoint

- [ ] All five links are green
- [ ] `show ip interface brief` shows `up / up` on both router interfaces
- [ ] PC1 pings the gateway and PC2
- [ ] You can explain why the internet ping fails right now

## Dig deeper

1. What does `show ip interface brief` say before you run `no shutdown`, and what does each of the status and protocol columns mean?
2. Run `show interfaces gigabitEthernet 0/0` on R1 and find the MAC address, duplex, speed, and error counters.
3. Run `show running-config` and compare it with `show startup-config` before and after `copy`.
4. Put PC2 on 192.168.10.20 (outside the /28). What happens, and why?
5. Open Simulation mode, ping from PC1 to PC2, and watch the ARP request and reply before the ICMP packets.

**Tomorrow, Day 3:** DHCP. The router hands out the addresses so the PCs configure themselves.
