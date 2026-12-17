# Test Plan: Small Office Network

Use this document to record expected and actual results during testing. A test should be marked **PASS** only after its expected result has been observed.

## 1. Final Acceptance Tests

| # | Test | Where / command | Expected result | Actual result | Pass/Fail |
|---|---|---|---|---|---|
| 1 | PC1 received DHCP configuration | PC1: `ipconfig` | Address in `192.168.10.4–192.168.10.14`, mask `255.255.255.240`, gateway `192.168.10.1` | IP: `192.168.10.5`, mask: `255.255.255.240`, gateway: `192.168.10.1` | PASS |
| 2 | PC2 received DHCP configuration | PC2: `ipconfig` | Address in the DHCP pool, different from PC1 | IP: `192.168.10.4`, mask: `255.255.255.240`, gateway: `192.168.10.1` | PASS |
| 3 | PC-to-PC communication | PC1: `ping 192.168.10.4` | PC1 successfully reaches PC2 | 4/4 successful replies | PASS |
| 4 | PC-to-gateway communication | PC1: `ping 192.168.10.1` | PC1 successfully reaches R1 | 4/4 successful replies | PASS |
| 5 | PC-to-ISP connectivity | PC1: `ping 203.0.113.1` | PC1 successfully reaches the ISP router | 4/4 successful replies during final verification; a later PAT test initially had one timeout followed by successful replies | PASS |
| 6 | PC-to-WebServer connectivity | PC1: `ping 198.51.100.10` | PC1 successfully reaches the simulated external WebServer | 4/4 successful replies during final verification; successful again during PAT testing without the ISP private-LAN return route | PASS |
| 7 | Traceroute | PC1: `tracert 198.51.100.10` | Three hops through R1, ISP, and WebServer | Three hops observed: `192.168.10.1` → `203.0.113.1` → `198.51.100.10` | PASS |
| 8 | R1 default route | R1: `show ip route` | `S* 0.0.0.0/0 [1/0] via 203.0.113.1` | Default route and gateway of last resort `203.0.113.1` verified | PASS |
| 9 | DHCP bindings | R1: `show ip dhcp binding` | Two active DHCP leases for the two PCs | `.4` → `0006.2A0A.2588`; `.5` → `0030.F21A.191B` | PASS |
| 10 | Router interface status | R1: `show ip interface brief` | Gi0/0 and Gi0/1 are `up/up` | Gi0/0 (`192.168.10.1`) and Gi0/1 (`203.0.113.2`) verified `up/up` | PASS |
| 11 | ISP return route in original routing design | ISP: `show ip route` | `S 192.168.10.0/28 [1/0] via 203.0.113.2` | Static return route was configured and verified during the original routing tests. It was later removed for the optional PAT experiment. | PASS |
| 12 | HTTP access (optional) | PC1 Web Browser: `http://198.51.100.10` | Default WebServer page loads | Cisco Packet Tracer default web page loaded successfully | PASS |

## 2. DNS Resolution Test

The DNS service was configured on the simulated WebServer. The DHCP pool also provides the DNS server address to clients.

| Test | Where / command | Expected result | Actual result | Pass/Fail |
|---|---|---|---|---|
| DNS name resolution | PC1: `ping www.smalloffice.test` | Domain resolves to `198.51.100.10` and ping succeeds | Resolved to `198.51.100.10`; 4 sent, 4 received, 0% loss | PASS |

### DNS record configured on WebServer

| Field | Value |
|---|---|
| Name | `www.smalloffice.test` |
| Type | A Record |
| Address | `198.51.100.10` |

## 3. Session Checkpoints

| Session | Checkpoint | Command / method | Expected result | Actual result | Status |
|---|---|---|---|---|---|
| Day 1 | Network topology created | Visual inspection | PCs connected to SW1, SW1 connected to R1, and WAN path connected to ISP and WebServer | Small office topology created in Packet Tracer | Complete |
| Day 2 | Network links connected | Visual inspection | Devices connected using the planned topology | Devices and links configured; all required communication links were established | Complete |
| Day 2 | Router interfaces configured | `show ip interface brief` | Required interfaces up/up | Gi0/0 and Gi0/1 verified up/up during later checks | PASS |
| Day 2 | Static PC reaches gateway | PC1: `ping 192.168.10.1` | Successful replies | 4/4 successful replies | PASS |
| Day 2 | R1 reaches ISP | R1: `ping 203.0.113.1` | Successful replies | 5/5 successful replies | PASS |
| Day 3 | DHCP lease received | PC1 and PC2: `ipconfig` | Each PC receives a valid address from the DHCP pool | PC1 received `.5`; PC2 received `.4` | PASS |
| Day 3 | DHCP bindings verified | R1: `show ip dhcp binding` | Two active leases | Two DHCP bindings verified | PASS |
| Day 3 | DHCP DORA process inspected | Packet Tracer Simulation Mode | Discover, Offer, Request, and Acknowledge messages observed | DHCP exchange inspected in Simulation Mode | Complete |
| Day 3 | DHCP experiments | DHCP configuration and client testing | DHCP behavior and address allocation understood and tested | Remaining DHCP experiments completed | Complete |
| Day 4 | PC reaches simulated external host | PC1: `ping 198.51.100.10` | Successful replies | Connectivity succeeded after the ISP return route was configured | PASS |
| Day 4 | Traceroute verified | PC1: `tracert 198.51.100.10` | Three expected hops | Three hops observed | PASS |
| Day 4 | DNS and HTTP verified | PC1 browser and command prompt | Domain resolves and web page loads | DNS resolution and HTTP access succeeded | PASS |
| Day 5 | Fault-injection exercises | See Section 4 | Each fault produces an observable symptom and is corrected | Three fault exercises completed and normal connectivity restored | Complete |
| Day 5 | Network security hardening | `show running-config` | Security configuration visible on R1, ISP, and SW1 | Enable secrets, console protection, banners, password obfuscation, and disabled VTY access verified | Complete |
| Day 5 | Configuration saved | `copy running-config startup-config` or `write` | Startup configuration saved successfully | R1, ISP, and SW1 configurations saved successfully | PASS |
| Day 5 | Final connectivity verification | Ping, DNS, and traceroute | Network continues working after security configuration | All final connectivity tests passed | PASS |
| Optional NAT/PAT | PAT verified without ISP private-LAN return route | Remove ISP route; test PC1 and PC2; inspect R1 translations | Both clients can reach the WebServer using R1's translated WAN address | PC1 reached the WebServer and resolved the DNS name; PC2 pinged the WebServer with 4/4 replies. R1 showed PC2 translations from `192.168.10.4` to `203.0.113.2`. | PASS |

## 4. Fault-Injection Tests (Day 5)

The purpose of these tests was to introduce controlled network problems, observe their symptoms, identify their causes, and restore normal operation.

| Fault | What was changed | Expected symptom | Actual result | Status |
|---|---|---|---|---|
| F1: R1 LAN interface shutdown | Executed `shutdown` on R1 Gi0/0 | PCs cannot reach their default gateway or external networks, but may still communicate locally through SW1 | PC1 could not ping gateway `.1` (4/4 loss), but could still ping PC2 `.4` (4/4 success). R1 showed Gi0/0 as administratively down/down. Interface was restored using `no shutdown`, and connectivity returned. | PASS |
| F2: Incorrect subnet mask | Changed PC1 mask from `/28` to `/24` | PC may make incorrect assumptions about which addresses are local; some communication can still work | PC1 retained connectivity to the gateway, PC2, ISP, and WebServer. The incorrect `/24` mask was identified and restored to `/28`. DHCP configuration was restored and verified. | PASS |
| F3: Incorrect DNS server | Changed PC1 DNS server to `192.168.10.99` | IP connectivity should work, but DNS name resolution should fail | PC1 could ping `198.51.100.10`, but `ping www.smalloffice.test` failed with a host-not-found message. DHCP was restored and domain resolution succeeded again. | PASS |

### Important troubleshooting observations

- **F1:** A failed gateway ping does not necessarily mean the entire LAN is down. PC-to-PC communication still worked because both PCs were connected to the same switch.
- **F2:** An incorrect subnet mask does not always cause immediate connectivity failure. In this test, the actual LAN and remote destinations were still reachable.
- **F3:** DNS and IP connectivity are different services. A PC can successfully reach an IP address while failing to resolve a domain name.

**Additional note:** The wrong DHCP `default-router` scenario was not part of the three fault exercises actually completed. The ISP return-route removal was later tested separately as part of the successful PAT extension in Section 6.

## 5. Security Hardening Verification

Security configuration was applied to R1, ISP, and SW1.

| # | Security check | Verification method | Expected result | Actual result | Status |
|---|---|---|---|---|---|
| 1 | Enable secret configured | `show running-config` | Enable secret stored as a hashed value | `enable secret 5 ...` observed on all three devices | PASS |
| 2 | Password encryption service enabled | `show running-config` | `service password-encryption` present | Configuration verified on R1, ISP, and SW1 | PASS |
| 3 | Console password configured | `show running-config` | Console line contains password and `login` | Console protection verified on all three devices | PASS |
| 4 | Login warning banner configured | `show running-config` | MOTD banner displayed in configuration | Warning banners verified on all three devices | PASS |
| 5 | Console output improved | `show running-config` | `logging synchronous` configured | Verified on all three devices | PASS |
| 6 | Remote VTY access disabled | `show running-config` | `transport input none` configured | VTY access disabled on R1, ISP, and SW1 | PASS |
| 7 | Configuration saved | `copy running-config startup-config` or `write` | Save operation completes successfully | All three devices reported successful saves | PASS |

**Security limitation:** `service password-encryption` provides Type 7 password obfuscation, which is reversible and should not be considered strong encryption. The enable secret is stored using a stronger hashed representation. VTY access was disabled for this lab; SSH-based remote management can be configured as a future improvement.

## 6. Optional NAT/PAT Extension

NAT/PAT was added as an optional extension after the core Day 5 tasks. The final objective was to verify that both office PCs could reach the simulated external WebServer through PAT even after the ISP's static route to the private office LAN had been removed.

### 6.1 Configuration verification

| # | Test | Where / command | Expected result | Actual result | Status |
|---|---|---|---|---|---|
| 1 | NAT inside interface | R1: `show running-config` | Gi0/0 contains `ip nat inside` | Configuration verified | PASS |
| 2 | NAT outside interface | R1: `show running-config` | Gi0/1 contains `ip nat outside` | Configuration verified | PASS |
| 3 | NAT access list | R1: `show running-config` | ACL permits `192.168.10.0 0.0.0.15` | ACL 1 verified | PASS |
| 4 | PAT overload rule | R1: `show running-config` | Inside source list uses Gi0/1 with `overload` | PAT overload configuration verified | PASS |
| 5 | Initial NAT translations | R1: `show ip nat translations` | Private client traffic appears translated to the WAN interface address | Dynamic translations observed for PC1 and PC2 using `203.0.113.2` | PASS |
| 6 | Initial NAT statistics | R1: `show ip nat statistics` | Inside/outside interfaces and translation activity displayed | An earlier check showed 9 translations and 9 hits while traffic was active | PASS |
| 7 | PC1 external connectivity with PAT | PC1: `ping 198.51.100.10` | Successful replies | 4/4 successful replies during the initial PAT test with the ISP return route present | PASS |
| 8 | PC2 external connectivity with PAT | PC2: `ping 198.51.100.10` | Successful replies | 4/4 successful replies during the initial PAT test with the ISP return route present | PASS |
| 9 | DNS with PAT | PC1: `ping www.smalloffice.test` | Domain resolves and ping succeeds | 4/4 successful replies during the initial PAT test | PASS |

### 6.2 Final experiment: PAT without the ISP private-LAN return route

The ISP's static route to the office LAN was removed:

```cisco
ISP# configure terminal
ISP(config)# no ip route 192.168.10.0 255.255.255.240 203.0.113.2
ISP(config)# end
ISP# show ip route
```

The ISP routing table was checked and confirmed that the route to `192.168.10.0/28` was no longer present.

| # | Test | Where / command | Expected result | Actual result | Status |
|---|---|---|---|---|---|
| 10 | PC1 reaches ISP WAN-side address | PC1: `ping 203.0.113.1` | PC1 receives replies through PAT | First packet timed out; the following three packets received replies (3/4 received). | PASS |
| 11 | PC1 reaches WebServer by IP | PC1: `ping 198.51.100.10` | PC1 receives replies through PAT | First packet timed out; the following three packets received replies (3/4 received). | PASS |
| 12 | PC1 reaches WebServer by DNS name | PC1: `ping www.smalloffice.test` | DNS resolves the name and the ping succeeds | Name resolved to `198.51.100.10`; 4/4 replies received. | PASS |
| 13 | PC2 reaches WebServer by IP | PC2: `ping 198.51.100.10` | PC2 receives replies through PAT | 4/4 replies received; 0% packet loss. | PASS |
| 14 | PC2 PAT translations inspected | R1: `show ip nat translations` immediately after PC2 ping | Inside-local `192.168.10.4` appears translated to inside-global `203.0.113.2` | Four ICMP translations were observed for PC2, using identifiers 9, 10, 11, and 12. | PASS |

### 6.3 Recorded PC2 translation evidence

The NAT translation table displayed:

```text
Pro  Inside global       Inside local        Outside local       Outside global
icmp 203.0.113.2:10      192.168.10.4:10     198.51.100.10:10    198.51.100.10:10
icmp 203.0.113.2:11      192.168.10.4:11     198.51.100.10:11    198.51.100.10:11
icmp 203.0.113.2:12      192.168.10.4:12     198.51.100.10:12    198.51.100.10:12
icmp 203.0.113.2:9       192.168.10.4:9      198.51.100.10:9     198.51.100.10:9
```

This confirms that PC2's private inside-local address, `192.168.10.4`, was translated to R1's inside-global WAN address, `203.0.113.2`. The ICMP identifiers distinguish the individual echo traffic entries.

### 6.4 NAT statistics and dynamic translation expiry

The statistics command was run after the translation table had been inspected:

```text
Total translations: 0 (0 static, 0 dynamic, 0 extended)

Outside Interfaces: GigabitEthernet0/1
Inside Interfaces: GigabitEthernet0/0

Hits: 9
Misses: 11
Expired translations: 11
```

The zero active translations in this later output do not invalidate the earlier translation table. Dynamic NAT entries can expire after traffic becomes inactive. The translation table was captured immediately after PC2's ping and showed the four expected ICMP entries. The successful ping and those captured translations are the evidence for the test.

### 6.5 PAT extension conclusion

**Result: PASS — optional NAT/PAT extension completed.**

Both PC1 (`192.168.10.5`) and PC2 (`192.168.10.4`) successfully reached the simulated WebServer after the ISP's static route to `192.168.10.0/28` was removed.

PAT translated the clients' private source addresses to R1's WAN address, `203.0.113.2`. The ISP therefore returned traffic to R1's WAN address rather than needing a route to the private office subnet. R1 used its translation state to forward returning traffic to the correct internal client.

## 7. Final Project Status

**Core project status: Completed. Optional NAT/PAT extension: Completed and verified.**

The Small Office Network was configured, tested, troubleshot, and secured in Cisco Packet Tracer.

Verified results include:

- DHCP configuration and address assignment for both PCs.
- Communication between PCs on the same LAN.
- Router gateway and ISP connectivity.
- R1 default route and the original ISP return route.
- End-to-end connectivity to the simulated WebServer.
- Three-hop traceroute.
- DNS name resolution.
- HTTP access to the WebServer.
- Three completed fault-injection and recovery exercises.
- Security hardening on R1, ISP, and SW1.
- Successful startup configuration saves on all three devices.
- PAT configuration and translation verification.
- Successful PC1 and PC2 connectivity to the simulated WebServer without the ISP's private-LAN return route.

**Important:** The external network in this Packet Tracer project is simulated using documentation IP addresses. Successful communication with `198.51.100.10` demonstrates connectivity within the lab, not access to the real public internet.
