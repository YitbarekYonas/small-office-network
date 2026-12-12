# Day 4: Default route, return route, end-to-end (2 hours)

**Goal:** the PCs reach the simulated internet.

### Background (20 min)

- A router forwards a packet using the **most specific matching route** in its routing table.
- A **default route** (`0.0.0.0/0`) matches everything, but it is the least specific, so it is used only when nothing else matches.
- Routing must work **both directions**: the ISP also needs a route back to 192.168.10.0/28.

### Step 1 (15 min): Predict

Write down what `show ip route` on R1 shows now (only connected routes). Then check:

```
R1# show ip route
```

### Step 2 (10 min): Add the default route

```
R1# configure terminal
R1(config)# ip route 0.0.0.0 0.0.0.0 203.0.113.1
R1(config)# end
R1# show ip route
```

Expected: `Gateway of last resort is 203.0.113.1 to network 0.0.0.0` and a line `S* 0.0.0.0/0 [1/0] via 203.0.113.1`. `S` = static, `*` = candidate default. `[1/0]` = administrative distance 1, metric 0.

### Step 3 (10 min): Test before fixing the return path

From PC1: `ping 198.51.100.10`. Expected: it **times out**. Explain why: the request reaches the server, but the ISP has no route for 192.168.10.0/28, so the reply is lost.

To prove it, from R1: `ping 198.51.100.10` works, because R1's source address 203.0.113.2 is directly connected to the ISP. Write down why that difference matters.

### Step 4 (10 min): Add the return route on ISP

```
ISP# configure terminal
ISP(config)# ip route 192.168.10.0 255.255.255.240 203.0.113.2
ISP(config)# end
ISP# show ip route
```

### Step 5 (20 min): Run all acceptance tests

Work through `tests/test-plan.md` tests 1 to 12 and record actual results.

`tracert 198.51.100.10` from a PC should show three hops: 192.168.10.1, 203.0.113.1, 198.51.100.10.

### Step 6 (20 min): Optional web and DNS test

On the WebServer, in **Services**, turn on HTTP and DNS. In DNS add an A record, name `www.smalloffice.test` to address 198.51.100.10. On PC1 open the Web Browser and visit `http://www.smalloffice.test`. This tests the DNS address handed out by DHCP.

### Step 7 (15 min): Save

```
R1# copy running-config startup-config
ISP# copy running-config startup-config
```

Copy each running config into `configs/` as text.

**Checkpoint Day 4:** all tests pass; you can explain why the ISP needs a return route and why a real ISP would not need one if the office used NAT.

**Commit:** `Day 4: default route, return route, end-to-end tests passing`
