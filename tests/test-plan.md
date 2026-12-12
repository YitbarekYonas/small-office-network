# Test Plan: Small Office

Fill in **Actual result** and **Pass/Fail** yourself during each session. Write the expected result first, then test.

## Acceptance tests (final)

| # | Test | Where / command | Expected result | Actual | Pass/Fail |
|---|---|---|---|---|---|
| 1 | PC1 got an address by DHCP | PC1 Command Prompt: `ipconfig` | IP in 192.168.10.4 to .14, mask 255.255.255.240, gateway 192.168.10.1, DNS 198.51.100.10 | | |
| 2 | PC2 got an address by DHCP | PC2: `ipconfig` | Same as above, a different address from PC1 | | |
| 3 | PC to PC | PC1: `ping <PC2 IP>` | Success (the first reply may time out while ARP resolves) | | |
| 4 | PC to gateway | PC1: `ping 192.168.10.1` | Success | | |
| 5 | PC to ISP link address | PC1: `ping 203.0.113.1` | Success | | |
| 6 | PC to internet host | PC1: `ping 198.51.100.10` | Success | | |
| 7 | Path check | PC1: `tracert 198.51.100.10` | 3 hops: 192.168.10.1, 203.0.113.1, 198.51.100.10 | | |
| 8 | Default route present | R1: `show ip route` | `S*  0.0.0.0/0 [1/0] via 203.0.113.1` and "Gateway of last resort is 203.0.113.1" | | |
| 9 | DHCP leases | R1: `show ip dhcp binding` | Two entries, with the PC MAC addresses | | |
| 10 | Interfaces up | R1: `show ip interface brief` | Gi0/0 and Gi0/1 both `up / up` | | |
| 11 | Return route present | ISP: `show ip route` | `S  192.168.10.0/28 [1/0] via 203.0.113.2` | | |
| 12 | Web page (optional) | PC1 Web Browser: `http://198.51.100.10` | Default server page loads | | |

## Session checkpoints

| Session | Checkpoint | Command | Expected |
|---|---|---|---|
| Day 2 | All links green | Visual | 5 green links |
| Day 2 | Router interfaces up | `show ip interface brief` | `up / up` |
| Day 2 | Static PC reaches gateway | PC1: `ping 192.168.10.1` | Success |
| Day 2 | R1 reaches ISP | R1: `ping 203.0.113.1` | Success |
| Day 3 | DHCP lease received | PC: `ipconfig` | Address in the pool |
| Day 4 | PC reaches the internet host | PC: `ping 198.51.100.10` | Success |

## Fault tests (session Day 5)

For each fault, record the symptom, the commands you used, the root cause, and the fix in `lab-notes.md`.

| Fault | Symptom to look for |
|---|---|
| F1 R1 Gi0/0 shut down | PCs lose their gateway and no link light on that side; `administratively down` |
| F2 Wrong `default-router` in DHCP pool | PCs get an address but cannot leave the LAN; `ping 192.168.10.1` fails |
| F3 ISP return route deleted | PC cannot ping `203.0.113.1` but R1 can; one-way traffic |
| F4 Wrong mask on a static PC (Day 2 exercise) | Ping works to some LAN addresses but not others |
