# 00 — The Big Picture: Engineering Corporation Network

> **How to use this study guide:** Read these 6 files in order (`00` → `05`). By the end, you will understand every single cable, VLAN, IP, router, service, and firewall rule in our project — and be ready for any question, live configuration task, or random fault the TA throws at you.

---

## 1. What Did We Build? (In Plain English)

We built a complete enterprise computer network for a fictional company called **Engineering Corporation** in Cisco Packet Tracer.

Think of the company as having **two physical buildings** connected over a WAN (Wide Area Network), plus a connection to the **external Internet**:

1. **Headquarters (HQ)** — The main office. Has 3 user departments (`ADMIN`, `ENGINEERING`, `IT`) plus a `SERVERS` zone (`DNS-WEB` and `ADMIN-WEB`).
2. **Branch Office** — A remote office in another location. Has 2 user groups (`BRANCH-STAFF` and `BRANCH-STUDENTS`).
3. **External Internet** — Simulated by an ISP router (`R-ISP`) connected to an external web server (`INTERNET-SERVER`).

### How the 4 Layers of Our Project Fit Together

Think of building this network like building an apartment building:

| Part | Role | Analogy | What It Does in Our Network |
|---|---|---|---|
| **Part 1** | Infrastructure (Loay) | **Walls, rooms & cables** | Connects all devices physically, splits switches into separate logical rooms (**VLANs**), and creates **trunks** to carry multiple VLANs between switches and routers. |
| **Part 2** | Routing (Antonious) | **Hallways, doors & GPS maps** | Gives each VLAN a doorway (**Router-on-a-Stick gateways**), connects HQ ↔ Branch ↔ ISP (**WAN links**), and uses **OSPF** + **Default Route** so routers automatically know how to reach every room. |
| **Part 3** | Network Services (Mostafa) | **Reception, phonebook & mailroom** | Gives PCs IP addresses automatically (**DHCP**), translates names like `www.cmps301.local` to IPs (**DNS**), hosts websites (**HTTP**), and translates private IPs to a public IP to reach the Internet (**NAT/PAT**). |
| **Part 4** | Security & Testing (Tasneem) | **Security guards & ID checks** | Uses **ACLs** on routers to block `BRANCH-STUDENTS` from `ADMIN`, and block `ENGINEERING` from opening `ADMIN` web pages (HTTP port 80) while still letting them ping `ADMIN`. |

---

## 2. Complete Network Topology Diagram

```text
                       +-----------------------+
                       |    INTERNET-SERVER    |
                       |   198.51.100.10/24    |
                       |   GW: 198.51.100.1    |
                       +-----------+-----------+
                                   | Fa0
                                   | G0/1 (198.51.100.1/24)
                       +-----------+-----------+
                       |         R-ISP         |  (NOT in OSPF!)
                       |  Static: 0/0 -> .113.2|
                       +-----------+-----------+
                                   | G0/0 (203.0.113.1/30)
                                   |  <-- Public WAN: 203.0.113.0/30
                                   | G0/2 (203.0.113.2/30) [NAT OUTSIDE]
                       +-----------+-----------+
                       |         R-HQ2         |  Edge Router: OSPF Area 0
                       |  Static 0/0 -> .113.1 |  + default-info originate
                       |  PAT Overload on G0/2 |  + NAT Inside on G0/0, G0/1
                       +-----+-----------+-----+
         G0/0 (10.0.0.6/30)  |           |  G0/1 (10.0.0.1/30)
            [NAT INSIDE]     |           |     [NAT INSIDE]
                             |           |
       WAN: 10.0.0.4/30      |           |      WAN: 10.0.0.0/30
                             |           |
         G0/1 (10.0.0.5/30)  |           |  G0/1 (10.0.0.2/30)
                  +----------+--+     +--+----------+
                  |    R-HQ1    |     |    R-BR1    |
                  | OSPF Area 0 |     | OSPF Area 0 |
                  | 3 DHCP Pools|     | 2 DHCP Pools|
                  | ACL on .20  |     | ACL on .70  |
                  +------+------+     +------+------+
                         | G0/0 (Trunk)      | G0/0 (Trunk)
                         | Subifs:           | Subifs:
                         | .10, .20, .30, .50| .60, .70
                         | G0/1 (Trunk)      | G0/1 (Trunk)
                  +------+------+     +------+------+
                  |   SW-HQ1    |     |   SW-BR1    |
                  | Fa0/1 HQ-PC1|V10  | Fa0/1 BR-PC1|V60
                  | Fa0/2 HQ-PC2|V10  | Fa0/2 BR-PC2|V60
                  | Fa0/3 HQ-PC3|V20  +------+------+
                  | Fa0/4 HQ-PC4|V30         | G0/2 (Trunk)
                  | Fa0/5 ADMIN |V10         | G0/1 (Trunk)
                  +------+------+     +------+------+
                         | G0/2 (Trunk)|   SW-BR2    |
                         | G0/1 (Trunk)| Fa0/1 BR-PC3|V70
                  +------+------+     | Fa0/2 BR-PC4|V70
                  |   SW-HQ2    |     +-------------+
                  | Fa0/1 HQ-PC5|V20
                  | Fa0/2 HQ-PC6|V30
                  | Fa0/3 HQ-PC7|V30
                  | Fa0/4 DNSWEB|V50
                  +-------------+
```

---

## 3. Master Cheat Sheet (Memorize These Numbers!)

### A. All 6 VLANs & Subnets (All use mask `255.255.255.0` = `/24`)

| VLAN | Name | Network | Gateway (Router Sub-if) | DHCP Pool Name | Excluded IPs | Devices in VLAN |
|---|---|---|---|---|---|---|
| **10** | `ADMIN` | `192.168.10.0/24` | `192.168.10.1` (`R-HQ1 G0/0.10`) | `HQ-ADMIN` | `.1 – .20` | `HQ-PC1`, `HQ-PC2`, `ADMIN-WEB` (`.10`) |
| **20** | `ENGINEERING` | `192.168.20.0/24` | `192.168.20.1` (`R-HQ1 G0/0.20`) | `HQ-ENGINEERING` | `.1 – .20` | `HQ-PC3`, `HQ-PC5` |
| **30** | `IT` | `192.168.30.0/24` | `192.168.30.1` (`R-HQ1 G0/0.30`) | `HQ-IT` | `.1 – .20` | `HQ-PC4`, `HQ-PC6`, `HQ-PC7` |
| **50** | `SERVERS` | `192.168.50.0/24` | `192.168.50.1` (`R-HQ1 G0/0.50`) | *None (Static)* | *N/A* | `DNS-WEB` (`.10`) |
| **60** | `BRANCH-STAFF` | `192.168.60.0/24` | `192.168.60.1` (`R-BR1 G0/0.60`) | `BRANCH-STAFF` | `.1 – .20` | `BR-PC1`, `BR-PC2` |
| **70** | `BRANCH-STUDENTS` | `192.168.70.0/24` | `192.168.70.1` (`R-BR1 G0/0.70`) | `BRANCH-STUDENTS` | `.1 – .20` | `BR-PC3`, `BR-PC4` |

> **Easy memory trick:** Every VLAN ID matches the 3rd octet of its IP!
> VLAN **10** → `192.168.10.x`, VLAN **20** → `192.168.20.x`, ..., VLAN **70** → `192.168.70.x`.
> Every gateway ends in **`.1`**. Every server ends in **`.10`**. Every DHCP client gets **`.21` or higher**.

### B. All 4 Router-to-Router / Server Links

| Link | Network | Mask | Side A | Side B |
|---|---|---|---|---|
| `R-HQ2 ↔ R-BR1` | `10.0.0.0/30` | `255.255.255.252` | `R-HQ2 G0/1` = `10.0.0.1` | `R-BR1 G0/1` = `10.0.0.2` |
| `R-HQ1 ↔ R-HQ2` | `10.0.0.4/30` | `255.255.255.252` | `R-HQ1 G0/1` = `10.0.0.5` | `R-HQ2 G0/0` = `10.0.0.6` |
| `R-ISP ↔ R-HQ2` | `203.0.113.0/30` | `255.255.255.252` | `R-ISP G0/0` = `203.0.113.1` | `R-HQ2 G0/2` = `203.0.113.2` |
| `R-ISP ↔ Internet` | `198.51.100.0/24` | `255.255.255.0` | `R-ISP G0/1` = `198.51.100.1` | `INTERNET-SERVER` = `198.51.100.10` |

### C. All 3 Servers

| Server | IP Address | Gateway | VLAN | Services Enabled |
|---|---|---|---|---|
| `DNS-WEB` | `192.168.50.10` | `192.168.50.1` | 50 | **DNS** (3 A-records) + **HTTP** (`CMPS301 Engineering Corporation / Internal Network Web Portal`) |
| `ADMIN-WEB` | `192.168.10.10` | `192.168.10.1` | 10 | **HTTP** (`http://www.admin.local`) |
| `INTERNET-SERVER` | `198.51.100.10` | `198.51.100.1` | External | **HTTP** (`CMPS301 External Internet Server`) |

### D. Hardware Models Used (100% Exact)
- **4 Routers:** Cisco `2911` (`R-HQ1`, `R-HQ2`, `R-BR1`, `R-ISP`)
- **4 Switches:** Cisco `2960` (`SW-HQ1`, `SW-HQ2`, `SW-BR1`, `SW-BR2`)
- **11 PCs:** `PC-PT` (`HQ-PC1..7`, `BR-PC1..4`)
- **3 Servers:** `Server-PT` (`DNS-WEB`, `ADMIN-WEB`, `INTERNET-SERVER`)

---

## 4. End-to-End Packet Journeys (How Everything Works Together!)

If the TA says: *"Trace what happens step-by-step when BR-PC3 opens `http://www.cmps301.local`"* — here is how all 4 parts of the project work together seamlessly:

### Journey 1: `BR-PC3` (VLAN 70) opens `http://www.cmps301.local` (PASSES)
1. **DHCP (already done at boot):** `BR-PC3` got IP `192.168.70.21`, Gateway `192.168.70.1`, DNS `192.168.50.10` from `R-BR1`.
2. **DNS Query:** `BR-PC3` doesn't know the IP of `www.cmps301.local`. It sends a **UDP port 53** packet to `192.168.50.10`.
3. **Layer 2 (Switching & Trunking):** Since `192.168.50.10` is in a different subnet, `BR-PC3` sends the frame to its default gateway (`R-BR1`). `SW-BR2` receives it on access port `Fa0/1` (VLAN 70), adds an **802.1Q VLAN 70 tag**, and forwards it across the trunk `G0/1` → `SW-BR1 G0/2` → trunk `G0/1` → `R-BR1 G0/0`.
4. **Security ACL Check on `R-BR1`:** `R-BR1` receives the tagged packet on sub-interface **`G0/0.70`**. Inbound ACL **`BRANCH-STUDENTS-IN`** checks it top-down:
   - Seq 10 (`deny ip 192.168.70.0/24 192.168.10.0/24`) → Doesn't match (destination is `.50.10`).
   - Seq 20 (`permit tcp ... .50.10 eq 80`) → Doesn't match (this is UDP 53).
   - Seq 30 (`permit udp 192.168.70.0/24 host 192.168.50.10 eq 53`) → **MATCH! PERMITTED!**
5. **OSPF Routing across WAN:** `R-BR1` looks up `192.168.50.0/24` in its routing table → learned via **OSPF (`O`)** via `10.0.0.1` (`R-HQ2`). `R-HQ2` looks up `192.168.50.0/24` → sends via `10.0.0.5` (`R-HQ1`).
6. **Delivery to `DNS-WEB`:** `R-HQ1` sees `192.168.50.0/24` is directly connected on `G0/0.50`, tags the frame with **VLAN 50**, sends through `SW-HQ1` → trunk → `SW-HQ2` → untagged out `Fa0/4` to `DNS-WEB`.
7. **DNS Reply:** `DNS-WEB` replies: *"www.cmps301.local = 192.168.50.10"*.
8. **HTTP Request:** Now `BR-PC3` sends a **TCP port 80** request to `192.168.50.10`. On `R-BR1 G0/0.70`, ACL Seq 20 (`permit tcp ... host 192.168.50.10 eq 80`) **MATCHES and PERMITS** it. `DNS-WEB` returns the web page: *"CMPS301 Engineering Corporation — Internal Network Web Portal"*.

---

### Journey 2: `HQ-PC1` (VLAN 10) opens `http://198.51.100.10` (External Internet — PASSES via NAT/PAT)
1. `HQ-PC1` (`192.168.10.21`) sees `198.51.100.10` is outside its subnet → sends packet to gateway `R-HQ1` (`192.168.10.1`).
2. `R-HQ1` has NO specific route for `198.51.100.0/24`, so it uses its **OSPF Default Route (`O*E2 0.0.0.0/0`)** pointing to `R-HQ2` (`10.0.0.6`).
3. `R-HQ2` matches its **Static Default Route (`S* 0.0.0.0/0`)** pointing out `G0/2` toward `R-ISP` (`203.0.113.1`).
4. **PAT (NAT Overload) happens on `R-HQ2`!** Because the packet entered a `nat inside` interface (`G0/0`) and is leaving a `nat outside` interface (`G0/2`), and source `192.168.10.21` matches the NAT ACL:
   - `R-HQ2` rewrites the **Source IP** from `192.168.10.21` → **`203.0.113.2`** (its public interface IP) and tracks the TCP source port in its NAT translation table.
5. `R-ISP` forwards the packet to `INTERNET-SERVER` (`198.51.100.10`).
6. `INTERNET-SERVER` replies to `203.0.113.2` (NOT `192.168.10.21` — the Internet doesn't even know private IPs exist!).
7. `R-ISP` sends the reply to `203.0.113.2` (`R-HQ2`). `R-HQ2` checks its NAT table, translates Destination IP back from `203.0.113.2` → `192.168.10.21`, and forwards it back to `HQ-PC1`!

---

### Journey 3: `HQ-PC3` (VLAN 20 — Engineering) tries to open `http://www.admin.local` (FAILS), then `ping 192.168.10.10` (PASSES)
1. **HTTP Attempt:** `HQ-PC3` resolves `www.admin.local` → `192.168.10.10` (DNS to VLAN 50 is allowed!). Then it sends a **TCP port 80** packet to `192.168.10.10`.
   - Packet hits `R-HQ1 G0/0.20` inbound → ACL **`ENGINEERING-IN`** checks **Seq 10**: `deny tcp 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255 eq 80`.
   - **MATCH! DROPPED!** Browser times out.
2. **Ping Attempt:** `HQ-PC3` sends an **ICMP** packet to `192.168.10.10`.
   - Packet hits `R-HQ1 G0/0.20` inbound → ACL **`ENGINEERING-IN`** checks:
     - Seq 10 (`deny tcp ... eq 80`) → Doesn't match (this is ICMP, not TCP 80).
     - Seq 20 (`permit ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255`) → **MATCH! PERMITTED!**
   - `R-HQ1` routes the ping out `G0/0.10` to `ADMIN-WEB` → **Ping succeeds!**
