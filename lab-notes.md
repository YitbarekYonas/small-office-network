# Lab Notes: Small Office

One entry per session. Write what you **actually saw**, not what theory says. The sample text under each heading shows the style and level of detail to aim for; replace it with your own results.

---

## Day 1: Setup, plan and topology

**Goal:** Plan addressing and topology before touching Packet Tracer.

**Topology**: Link Light Observation
During my Packet Tracer topology setup, I observed:
- Copper Straight-Through cables: Green indicators appeared on the PC-to-switch connections, showing that the physical links were active.
- Copper Crossover cables: Red indicators appeared on the router-to-router and router-to-server connections in my topology.

**What I did:**
- Counted devices (about 10 including growth) and chose a /28.
- Allocated: router .1, switch .2, printer .3, DHCP pool .4 to .14.
- Chose a /30 for the ISP link, and a separate /24 for the simulated internet.

**Problems / mistakes:** (example) First I used 192.168.10.0/29, then realised it gives only 6 hosts, too few to leave room for growth.

**What I learned:** The block size of /28 is 16, so valid subnets are .0, .16, .32 and so on. A bad pool range is cheaper to fix on paper than in a config.

---

## Day 2: Configure the LAN

**Goal:** Place devices, cable them correctly, bring interfaces up, test static addressing.

**What I did:** Placed PC1, PC2, SW1 (2960), R1 and ISP (2911), WebServer. Used straight-through for PC to switch and switch to router, and crossover for router to router and router to server.

**Commands used:** `no shutdown`, `ip address`, `description`, `show ip interface brief`, `ping`.

**What I saw:** (example) The R1 Gi0/0 link was red until I ran `no shutdown`. `show ip interface brief` said `administratively down / down` first, then `up / up`.

**Problems / fixes:** (example) PC1 could not ping the router because I typed the mask 255.255.255.0 instead of 255.255.255.240. Fixed it. This is the same Layer 3 setting as the F4 test.

**What I learned:** Router interfaces are shut down by default; link colour alone does not show which end is the problem.

---

## Day 3: DHCP

**Goal:** Let the router hand out addresses automatically.

**What I did:** Excluded .1 to .3, created pool SMALL-OFFICE-LAN, switched both PCs from static to DHCP.

**What I saw:** (example) PC1 got 192.168.10.4 and PC2 got 192.168.10.5. `show ip dhcp binding` listed both MAC addresses.

**Problems / fixes:** (example) I forgot the exclusion at first and the router's own address was in the pool. I added `ip dhcp excluded-address` before any lease was given out.

**What I learned:** DHCP is four steps (Discover, Offer, Request, Ack). In Simulation mode I could see each one.

---

## Day 4: Default route and internet side

**Goal:** Give R1 a way out and the ISP a way back.

**What I did:** Added `ip route 0.0.0.0 0.0.0.0 203.0.113.1` on R1 and the return route on ISP.

**What I saw:** (example) Before the return route, `ping 198.51.100.10` timed out. After it, ping and `tracert` worked with 3 hops.

**What I learned:** Routing must work in both directions. `S*` marks the default route and "gateway of last resort" is the same thing.

---

## Day 5: Faults and hardening

| Fault | Symptom | Commands I used | Root cause | Fix |
|---|---|---|---|---|
| F1 | | | | |
| F2 | | | | |
| F3 | | | | |

**Hardening done:** enable secret, console password, banner, password encryption.

**Final test result:** (x / 12 acceptance tests passed)

**What I would do differently:**

---

## Skills checklist

- [ ] Choose a subnet size and justify it
- [ ] Write a full IP plan with no overlaps
- [ ] Pick the correct cable for each link
- [ ] Configure router interfaces and verify them
- [ ] Configure DHCP with exclusions
- [ ] Configure and explain a default route and a return route
- [ ] Troubleshoot by layer
