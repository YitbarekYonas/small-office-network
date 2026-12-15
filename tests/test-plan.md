# Test Plan: Small Office

Fill in **Actual result** and **Pass/Fail** during each session. Write the expected result first, then test.

## Acceptance tests (final)

| # | Test | Where / command | Expected result | Actual | Pass/Fail |
|---|---|---|---|---|---|
| 1 | PC1 got an address by DHCP | PC1 Command Prompt: `ipconfig` | IP in 192.168.10.4 to .14, mask 255.255.255.240, gateway 192.168.10.1, DNS 198.51.100.10 | IP: `192.168.10.4`, mask: `255.255.255.240`, gateway: `192.168.10.1` | PASS |
| 2 | PC2 got an address by DHCP | PC2: `ipconfig` | Same as above, a different address from PC1 | IP: `192.168.10.5`, mask: `255.255.255.240`, gateway: `192.168.10.1` | PASS |
| 3 | PC to PC | PC1: `ping 192.168.10.5` | Success (the first reply may time out while ARP resolves) | 4/4 successful replies | PASS |
| 4 | PC to gateway | PC1: `ping 192.168.10.1` | Success | 4/4 successful replies | PASS |
| 5 | PC to ISP link address | PC1: `ping 203.0.113.1` | Success | 4/4 successful replies after ISP return route was configured | PASS |
| 6 | PC to internet host | PC1: `ping 198.51.100.10` | Success | First attempt timed out; subsequent attempt succeeded with 4/4 replies | PASS |
| 7 | Path check | PC1: `tracert 198.51.100.10` | 3 hops: 192.168.10.1, 203.0.113.1, 198.51.100.10 | Three hops observed: `192.168.10.1` → `203.0.113.1` → `198.51.100.10` | PASS |
| 8 | Default route present | R1: `show ip route` | `S* 0.0.0.0/0 [1/0] via 203.0.113.1` and "Gateway of last resort is 203.0.113.1" | Both default-route entry and gateway of last resort verified | PASS |
| 9 | DHCP leases | R1: `show ip dhcp binding` | Two entries, with the PC MAC addresses | `.4` → `0030.F21A.191B`; `.5` → `0006.2A0A.2588` | PASS |
| 10 | Interfaces up | R1: `show ip interface brief` | Gi0/0 and Gi0/1 both `up / up` | Gi0/0 (`192.168.10.1`) and Gi0/1 (`203.0.113.2`) both up/up | PASS |
| 11 | Return route present | ISP: `show ip route` | `S 192.168.10.0/28 [1/0] via 203.0.113.2` | Static return route visible in ISP routing table | PASS |
| 12 | Web page (optional) | PC1 Web Browser: `http://198.51.100.10` | Default server page loads | Cisco Packet Tracer default web page loaded successfully | PASS |

**Note about DHCP DNS:** The DHCP pool was configured with `dns-server 198.51.100.10`. DNS resolution was independently tested using the domain name in the additional test below.

## Additional test: DNS resolution

| Test | Where / command | Expected result | Actual | Pass/Fail |
|---|---|---|---|---|
| DNS name resolution | PC1: `ping www.smalloffice.test` | Domain resolves to `198.51.100.10` and ping succeeds | Resolved to `198.51.100.10`; 4 sent, 4 received, 0% loss | PASS |

**DNS record configured on WebServer:**

| Field | Value |
|---|---|
| Name | `www.smalloffice.test` |
| Type | A Record |
| Address | `198.51.100.10` |

## Session checkpoints

| Session | Checkpoint | Command | Expected | Actual result | Status |
|---|---|---|---|---|---|
| Day 2 | All links green | Visual | 5 green links | Not separately recorded | Not verified |
| Day 2 | Router interfaces up | `show ip interface brief` | `up / up` | Router interfaces were verified during Day 4; Gi0/0 and Gi0/1 were up/up | Verified during Day 4 |
| Day 2 | Static PC reaches gateway | PC1: `ping 192.168.10.1` | Success | 4/4 successful | PASS |
| Day 2 | R1 reaches ISP | R1: `ping 203.0.113.1` | Success | 5/5 successful | PASS |
| Day 3 | DHCP lease received | PC: `ipconfig` | Address in the pool | PC1 received `.4`; PC2 received `.5` | PASS |
| Day 4 | PC reaches the internet host | PC: `ping 198.51.100.10` | Success | 4/4 successful after return route configuration | PASS |

## Fault tests (session Day 5)

For each fault, record the symptom, the commands you used, the root cause, and the fix in `lab-notes.md`.

| Fault | Symptom to look for | Actual result |
|---|---|---|
| F1 R1 Gi0/0 shut down | PCs lose their gateway and no link light on that side; `administratively down` | Not tested yet |
| F2 Wrong `default-router` in DHCP pool | PCs get an address but cannot leave the LAN; `ping 192.168.10.1` fails | Not tested yet |
| F3 ISP return route deleted | PC cannot ping `203.0.113.1` but R1 can; one-way traffic | Not tested yet |
| F4 Wrong mask on a static PC (Day 2 exercise) | Ping works to some LAN addresses but not others | Tested during Day 2; PC1's `/24` mask was restored to `/28`, and connectivity was verified again |

## Final Day 4 result

**Status: All 12 core acceptance tests passed, including the optional HTTP test. The additional DNS test also passed.**

Verified:
- DHCP addressing for both PCs.
- Local network connectivity.
- R1 default route.
- ISP return route.
- End-to-end communication with the simulated WebServer.
- Three-hop traceroute.
- Router interface status.
- DHCP bindings.
- HTTP access.
- DNS name resolution.

**Important:** The Day 5 fault-injection exercises and the remaining Day 3 DHCP experiments are still pending. They should not be marked complete until actually performed.