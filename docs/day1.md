# Day 1: Setup, plan, and build the topology (2 hours)

**Goal:** by the end of today you have a working project folder, a clear plan, and a fully cabled network in Packet Tracer. No configuration yet.

**The brief:** a two-person bookkeeping practice is moving into a converted shop with a fibre line and no network. Deliver the smallest network that works: one router, one switch, two staff PCs, automatic addressing (DHCP), and a route to the internet.

**Skills this project practises:** static addressing, default route, DHCP, switching.

| Time | Task |
|---|---|
| 20 min | Tool and folder setup |
| 25 min | The plan (the answers are given so you can build immediately) |
| 35 min | Place devices and cable them |
| 20 min | Read the link lights and explain them |
| 10 min | Save, screenshot, commit |
| 10 min | Dig deeper (your own exploration) |

---

## Step 1: Setup (20 min)

**Tools (all free):** Cisco Packet Tracer (from netacad.com), draw.io (diagrams.net), VS Code, Git. Wireshark is optional for later.

**Create the project folder and repository:**

```
mkdir -p small-office-network/{design,configs,tests,docs,packet-tracer}
cd small-office-network
git init
```

Copy in the kit files (`README.md`, `lab-notes.md`, `design/`, `configs/`, `tests/`, `docs/`). Then:

```
git add .
git commit -m "Day 1: project structure"
```

## Step 2: The plan (25 min)

Read this, and make sure you understand every number. You will meet each one again in the next four days.

**Subnet sizing.** Count devices: 2 PCs, the router, the switch (future), a printer (future), plus growth to about 10 in total. Usable hosts = 2^h - 2, where h is the number of host bits.

- /29 gives 6, which is too tight.
- **/28 gives 14, which fits.** Mask 255.255.255.240, block size 16.

**The three subnets**

| Segment | Subnet | Why |
|---|---|---|
| Office LAN | 192.168.10.0/28 | Private range, smallest block that fits |
| Router to ISP | 203.0.113.0/30 | A point-to-point link needs exactly 2 addresses |
| Simulated internet | 198.51.100.0/24 | Stands in for the internet (both ranges are reserved for documentation) |

**Inside the office LAN**

| Address | Use |
|---|---|
| .0 | Network address |
| .1 | Router, the default gateway |
| .2 | Switch management (reserved) |
| .3 | Printer (reserved) |
| .4 to .14 | DHCP pool |
| .15 | Broadcast address |

**IP table**

| Device | Interface | IP | Mask | Gateway |
|---|---|---|---|---|
| R1 | Gi0/0 (LAN) | 192.168.10.1 | 255.255.255.240 | n/a |
| R1 | Gi0/1 (to ISP) | 203.0.113.2 | 255.255.255.252 | n/a |
| ISP | Gi0/0 (to R1) | 203.0.113.1 | 255.255.255.252 | n/a |
| ISP | Gi0/1 (to server) | 198.51.100.1 | 255.255.255.0 | n/a |
| PC1, PC2 | NIC | DHCP (.4 to .14) | 255.255.255.240 | 192.168.10.1 |
| WebServer | Fa0 | 198.51.100.10 | 255.255.255.0 | 198.51.100.1 |

**Routes:** R1 sends everything unknown to the ISP (default route). The ISP needs a route back to 192.168.10.0/28. Without it, replies are lost.

## Step 3: Place the devices (15 min)

In Packet Tracer, place and rename:

| Name | Device |
|---|---|
| PC1, PC2 | PC (End Devices) |
| SW1 | Switch 2960-24TT |
| R1, ISP | Router 2911 |
| WebServer | Server (End Devices) |

Layout, left to right: PC1 and PC2, SW1, R1, ISP, WebServer. Rename by clicking the device and editing the **Display Name**.

## Step 4: Cable it (20 min)

Rule from your physical-layer lesson: **unlike devices use straight-through, like devices use crossover.** PC and router count as one kind, switch as the other.

| # | From | To | Cable |
|---|---|---|---|
| 1 | PC1 Fa0 | SW1 Fa0/1 | Copper straight-through |
| 2 | PC2 Fa0 | SW1 Fa0/2 | Copper straight-through |
| 3 | SW1 Fa0/24 | R1 Gi0/0 | Copper straight-through |
| 4 | R1 Gi0/1 | ISP Gi0/0 | Copper crossover |
| 5 | ISP Gi0/1 | WebServer Fa0 | Copper crossover |

Choose the cable from the **Connections** panel, click a device, pick the port, then click the other device and its port.

## Step 5: Read the link lights (20 min)

Wait about 30 seconds, then record what you see.

| Link | Expected | Why |
|---|---|---|
| 1 and 2 (PC to switch) | Amber, then green | A switch port waits for Spanning Tree to decide it is safe to forward, about 30 seconds |
| 3 (switch to R1) | Red at the router end | Router interfaces are shut down by default |
| 4 (R1 to ISP) | Red at both ends | Both router interfaces are shut down |
| 5 (ISP to server) | Red at the router end | The ISP interface is shut down |

If a link is red that should not be, check the cable type and the port you plugged into. Red here is normal and not a mistake. Tomorrow you bring each interface up with `no shutdown`.

## Step 6: Save and commit (10 min)

1. Save as `packet-tracer/day1-topology.pkt`.
2. Screenshot the topology and save it as `design/topology.png`. In draw.io you can instead redraw it with the interface names and subnets labelled.
3. Tick Day 1 in the README checklist and add a Day 1 entry to `lab-notes.md` with the lights you saw.

```
git add .
git commit -m "Day 1: topology built and cabled"
```

---

## Checkpoint

- [ ] All 6 devices placed and renamed
- [ ] All 5 links cabled with the right cable type
- [ ] You can explain why links 1 and 2 turn green but 3 to 5 stay red
- [ ] You can explain the three subnets and where .1, .2, .3 and the pool sit

## Dig deeper (your own exploration)

These are optional and are where most of the learning happens:

1. Use a **wrong** cable on one link. What does Packet Tracer do, and does it match what auto-MDIX would do on real hardware?
2. Click the switch, open the CLI, and run `show interfaces status`. Which ports are `connected` and which are `notconnect`?
3. Work out by hand which /28 subnet 192.168.10.100 belongs to. (Answer: 192.168.10.96/28.)
4. Look up the private ranges in RFC 1918 and the documentation ranges in RFC 5737.
5. Why do you think the amber light appears on a switch port at all?

**Tomorrow, Day 2:** configure the switch and routers, bring every interface up, and prove the LAN works with static addressing.
