# 05 — TA Discussion Survival Guide (Faults, Live Tasks, Q&A & Command Sheet)

> **What happens in the 20-minute TA assessment (Section 2C of the project doc):**
> 1. The TA asks each student different questions (about ANY part of the network).
> 2. The TA requests live demonstrations & IOS `show` commands.
> 3. The TA **introduces 1 random fault** and asks you to **diagnose and repair it**.
> 4. The TA gives each student a **small live configuration task**.

This file prepares you for ALL FOUR!

---

## PART 1: Troubleshooting Playbook (For the TA's Random Fault!)

When the TA breaks something and says *"Fix it!"*, **DO NOT PANIC**. Always troubleshoot **Bottom-Up (Layer 1 → Layer 2 → Layer 3 → Services/ACL)**:

1. **Check link lights / `show ip interface brief`** (Is a port `administratively down`?)
2. **Check PC IP (`ipconfig /all`)** (Did it get a valid DHCP IP, or `169.254.x.x` APIPA?)
3. **Ping step-by-step:** PC → Own Gateway → Remote Gateway → Destination Server. Wherever ping stops, **that router/link is where the bug is!**

### Top 12 Faults TAs Love to Inject in Packet Tracer

| # | Symptom You See | Likely TA Fault | Diagnostic Command | Exact Fix |
|---|---|---|---|---|
| **1** | Red link light; interface is `administratively down` | TA ran `shutdown` on a router or switch interface (or on `G0/0` parent interface!) | `show ip interface brief` | `int <if>` → `no shutdown` |
| **2** | One PC gets `169.254.x.x` or can't ping its gateway | Wrong VLAN assigned on its switch access port | `show vlan brief` on switch | `int Fa0/x` → `switchport access vlan <correct_id>` |
| **3** | ALL PCs on `SW-HQ2` or `SW-BR2` (or whole site) lose gateway & DHCP | Trunk port between switches or switch-to-router was changed to `access` mode, or VLAN deleted | `show interfaces trunk` & `show vlan brief` | `int G0/x` → `switchport mode trunk` (and recreate missing VLAN if deleted) |
| **4** | One specific VLAN can't reach its gateway, others work | Wrong `encapsulation dot1Q <id>` or wrong IP/mask on router sub-interface | `show running-config` on `R-HQ1`/`R-BR1` | `int G0/0.<vlan>` → `encapsulation dot1Q <vlan>` + correct IP |
| **5** | HQ can't ping Branch (or vice versa), but local VLANs work | Missing/wrong `network` statement or wrong `area` in OSPF, OR `passive-interface` on WAN link | `show ip ospf neighbor` & `show ip route` & `show running-config` | Add missing `network <net> <wildcard> area 0` or `no passive-interface G0/1` under `router ospf 1` |
| **6** | Internal PCs can ping each other & Branch, but CANNOT reach `198.51.100.10` | Missing static default route on `R-HQ2` OR missing `default-information originate` in OSPF | `show ip route` on `R-HQ2` (check `S*`) and `R-HQ1` (check `O*E2`) | On `R-HQ2`: `ip route 0.0.0.0 0.0.0.0 203.0.113.1` and under `router ospf 1`: `default-information originate` |
| **7** | `R-HQ2` CAN ping `198.51.100.10`, routes look fine, but internal PCs CANNOT open `http://198.51.100.10` | **NAT/PAT fault on `R-HQ2`!** Missing `ip nat inside`/`outside`, missing subnet in `access-list 1`, or missing `overload` | `show ip nat statistics` & `show ip nat translations` & `show run` on `R-HQ2` | Fix `ip nat inside` (`G0/0`, `G0/1`), `ip nat outside` (`G0/2`), ACL 1, and `ip nat inside source list 1 interface G0/2 overload` |
| **8** | PC gets IP via DHCP, can ping by IP (`192.168.50.10`), but `http://www.cmps301.local` fails | **DNS fault!** Wrong `dns-server` in DHCP pool, DNS service turned OFF on `DNS-WEB`, or typo in DNS A-record | `ipconfig /all` on PC, `nslookup www.cmps301.local`, check `DNS-WEB` Services → DNS | Fix `dns-server 192.168.50.10` in DHCP pool, or turn DNS ON / fix A-record on `DNS-WEB` |
| **9** | PC gets `192.168.10.2` (inside `.1-.20` range!) or IP conflict with `ADMIN-WEB` | Missing `ip dhcp excluded-address` on `R-HQ1` or `R-BR1` | `show running-config \| section dhcp` | Add `ip dhcp excluded-address 192.168.X.1 192.168.X.20`, then `clear ip dhcp binding *` and renew DHCP on PC |
| **10** | `ENGINEERING` CAN still open `http://192.168.10.10` (should FAIL!) | ACL `ENGINEERING-IN` rule order reversed (`permit ip` before `deny tcp eq 80`), OR ACL not applied to `G0/0.20 in`, OR wrong direction (`out`) | `show access-lists` & `show ip int G0/0.20` on `R-HQ1` | Put `deny tcp ... eq 80` at Seq 10 before `permit ip`, and apply `ip access-group ENGINEERING-IN in` on `G0/0.20` |
| **11** | `BRANCH-STUDENTS` loses ALL connectivity (can't even reach Internet or `DNS-WEB`) | Missing `permit ip any any` at bottom of `BRANCH-STUDENTS-IN` (implicit deny!) | `show access-lists` on `R-BR1` | `ip access-list extended BRANCH-STUDENTS-IN` → `50 permit ip any any` |
| **12** | `R-ISP` can't return packets from `INTERNET-SERVER` | `INTERNET-SERVER` wrong default gateway, HTTP service turned OFF, or `R-ISP` interface down | Check `INTERNET-SERVER` IP Config & Services → HTTP; `show ip int brief` on `R-ISP` | Set GW `198.51.100.1`, turn HTTP ON, `no shutdown` on `R-ISP` |

---

## PART 2: Practice Live Configuration Tasks (With Exact Commands!)

The TA might give you a 2-minute live task on Packet Tracer. Here are the most likely ones:

### Task 1: Add a new DNS record (e.g., `portal.cmps301.local → 192.168.50.10`)
- Click **`DNS-WEB`** → **Services** → **DNS** → Name: `portal.cmps301.local`, Type: `A Record`, Address: `192.168.50.10` → Click **Add**.
- Verify on any PC: `nslookup portal.cmps301.local`.

### Task 2: Block `IT` (VLAN 30) from accessing `INTERNET-SERVER` (`198.51.100.10`)
- Best placement: **closest to source** → on **`R-HQ1`** inbound on **`G0/0.30`**!
```ios
R-HQ1(config)# ip access-list extended IT-IN
R-HQ1(config-ext-nacl)# 10 deny ip 192.168.30.0 0.0.0.255 host 198.51.100.10
R-HQ1(config-ext-nacl)# 20 permit ip any any
R-HQ1(config-ext-nacl)# exit
R-HQ1(config)# interface G0/0.30
R-HQ1(config-subif)# ip access-group IT-IN in
```
- Verify: `HQ-PC4` tries `http://198.51.100.10` (FAIL) and `ping 192.168.10.10` (PASS), then `show access-lists` on `R-HQ1`.

### Task 3: Block `BRANCH-STUDENTS` from pinging `DNS-WEB` (ICMP), while keeping HTTP & DNS working
- Edit existing ACL `BRANCH-STUDENTS-IN` on **`R-BR1`** (insert at sequence `45`, BEFORE `50 permit ip any any`!):
```ios
R-BR1(config)# ip access-list extended BRANCH-STUDENTS-IN
R-BR1(config-ext-nacl)# 45 deny icmp 192.168.70.0 0.0.0.255 host 192.168.50.10
```
- Verify: `BR-PC3` pings `192.168.50.10` (FAIL), opens `http://www.cmps301.local` (PASS).

### Task 4: Move a PC (e.g., `HQ-PC7`) from VLAN 30 to VLAN 10
- On **`SW-HQ2`** (`HQ-PC7` is on `Fa0/3`):
```ios
SW-HQ2(config)# interface Fa0/3
SW-HQ2(config-if)# switchport access vlan 10
```
- On **`HQ-PC7`** → Desktop → IP Configuration → click **Static** then back to **DHCP** (or in Command Prompt: `ipconfig /release` then `ipconfig /renew`). It should now get `192.168.10.2x`!

### Task 5: Exclude `.1 – .30` instead of `.1 – .20` for VLAN 20 (`HQ-ENGINEERING`)
- On **`R-HQ1`**:
```ios
R-HQ1(config)# no ip dhcp excluded-address 192.168.20.1 192.168.20.20
R-HQ1(config)# ip dhcp excluded-address 192.168.20.1 192.168.20.30
R-HQ1(config)# end
R-HQ1# clear ip dhcp binding *
```
- Renew DHCP on `HQ-PC3` and `HQ-PC5` → they now get `.31`, `.32`!

### Task 6: Add a completely new VLAN 40 (`HR`, `192.168.40.0/24`) at HQ
1. **Switches (`SW-HQ1`, `SW-HQ2`):** `vlan 40` → `name HR`, assign port to `switchport access vlan 40`.
2. **`R-HQ1` sub-interface:** `int G0/0.40` → `encapsulation dot1Q 40` → `ip address 192.168.40.1 255.255.255.0`.
3. **`R-HQ1` OSPF:** `router ospf 1` → `network 192.168.40.0 0.0.0.255 area 0`.
4. **`R-HQ1` DHCP:** `ip dhcp excluded-address 192.168.40.1 192.168.40.20` + `ip dhcp pool HQ-HR` (network, default-router, dns-server).
5. **`R-HQ2` NAT:** `access-list 1 permit 192.168.40.0 0.0.0.255`.

*(Look how Task 6 touches ALL 4 roles in 5 quick steps!)*

---

## PART 3: Top 20 Rapid-Fire TA Questions & Crisp Answers

1. **Q: How many broadcast domains exist in our internal LANs?**
   - **A:** 6 LAN broadcast domains (1 per VLAN: 10, 20, 30, 50, 60, 70), plus 3 point-to-point WAN links and 1 Internet server LAN.
2. **Q: Why do we use Cisco 2960 switches and Cisco 2911 routers?**
   - **A:** 2960 is a Layer 2 managed switch supporting 802.1Q VLANs & trunking; 2911 is an ISR router with 3 GigabitEthernet ports (`G0/0`, `G0/1`, `G0/2`), which `R-HQ2` specifically needs for its 3 WAN links!
3. **Q: What protocol adds the VLAN tag on trunk links?**
   - **A:** **IEEE 802.1Q** (adds a 4-byte tag containing the 12-bit VLAN ID).
4. **Q: Why does `SW-HQ1` need VLAN 50 configured even though `DNS-WEB` is plugged into `SW-HQ2`?**
   - **A:** Because VLAN 50 frames must traverse `SW-HQ1` between `SW-HQ2` and `R-HQ1`. If VLAN 50 doesn't exist on `SW-HQ1`, it drops those frames.
5. **Q: What is Router-on-a-Stick?**
   - **A:** Using one physical router interface connected to a switch trunk port, divided into logical sub-interfaces (one per VLAN with `encapsulation dot1Q <id>`), to route traffic between VLANs.
6. **Q: Why don't we assign an IP address to `R-HQ1 G0/0` itself?**
   - **A:** Because `G0/0` is a trunk parent interface carrying multiple tagged VLANs; each VLAN's gateway IP belongs on its own sub-interface (`G0/0.10`, `.20`, `.30`, `.50`). Only `no shutdown` is needed on `G0/0`.
7. **Q: Why `/30` for WAN links?**
   - **A:** `/30` (`255.255.255.252`) provides exactly 2 usable host IPs ($2^2 - 2 = 2$), which is ideal for point-to-point router links without wasting addresses.
8. **Q: What does the wildcard mask `0.0.0.3` mean in OSPF?**
   - **A:** `0` means "must match this bit", `1` means "don't care". `0.0.0.3` is the bitwise inverse of `255.255.255.252` (`/30`), matching the 4-address block (e.g., `10.0.0.4 – 10.0.0.7`).
9. **Q: What metric does OSPF use to choose the best path?**
   - **A:** **Cost**, calculated from interface bandwidth ($\text{Cost} = \frac{100\text{ Mbps}}{\text{Bandwidth}}$).
10. **Q: Why is `R-ISP` excluded from OSPF?**
    - **A:** `R-ISP` is an external provider outside our administrative domain (autonomous system). Internal routing protocols like OSPF stay strictly inside the enterprise.
11. **Q: How do `R-HQ1` and `R-BR1` know how to reach the Internet without manual static routes?**
    - **A:** `R-HQ2` has a static default route (`0.0.0.0/0 → 203.0.113.1`) and runs `default-information originate` inside OSPF, automatically advertising it as `O*E2 0.0.0.0/0` to `R-HQ1` and `R-BR1`.
12. **Q: What are the 4 steps of DHCP?**
    - **A:** **DORA** — Discover (broadcast), Offer, Request, Acknowledge (ACK).
13. **Q: Why did we reserve `.1 – .20` in every DHCP pool?**
    - **A:** To reserve addresses for static devices like gateways (`.1`) and servers (`ADMIN-WEB` at `.10`) so DHCP never causes IP conflicts.
14. **Q: What ports do DNS, HTTP, and DHCP use?**
    - **A:** DNS = **UDP/TCP 53**, HTTP = **TCP 80**, DHCP = **UDP 67 (server) / 68 (client)**.
15. **Q: What is the difference between Static NAT, Dynamic NAT, and PAT (NAT Overload)?**
    - **A:** Static NAT = permanent 1-to-1 private-to-public mapping. Dynamic NAT = dynamic 1-to-1 from a pool of public IPs. **PAT (Overload)** = **many-to-1**, sharing ONE public IP (`203.0.113.2`) across all internal hosts by differentiating them with unique **port numbers**.
16. **Q: On `R-HQ2`, which interfaces are `ip nat inside` and which is `ip nat outside`?**
    - **A:** `G0/0` (to `R-HQ1`) and `G0/1` (to `R-BR1`) are **`ip nat inside`**; `G0/2` (to `R-ISP`) is **`ip nat outside`**.
17. **Q: Why are Extended ACLs placed close to the source, while Standard ACLs are placed close to the destination?**
    - **A:** Extended ACLs check BOTH source and destination, so placing them near the source drops bad traffic immediately without wasting bandwidth. Standard ACLs only check source IP — placing them near the source would accidentally block that source from reaching ALL destinations!
18. **Q: What happens if a packet doesn't match ANY rule in an ACL?**
    - **A:** It hits the hidden **implicit `deny ip any any`** at the bottom and gets dropped! That's why both our ACLs end with an explicit `permit ip any any`.
19. **Q: In `ENGINEERING-IN`, why must `deny tcp ... eq 80` come before `permit ip ...`?**
    - **A:** Because ACLs use **top-down first-match** processing. Since TCP port 80 is a subset of IP, putting `permit ip` first would match HTTP traffic and permit it, making the `deny` line unreachable!
20. **Q: What happens when `HQ-PC1` pings `BR-PC1` for the very first time and the first packet times out (`Request timed out`) while the next 3 succeed?**
    - **A:** **ARP resolution!** The first ICMP echo timed out while the routers/PCs resolved MAC addresses via ARP; once cached in the ARP tables, the remaining pings succeed.

---

## PART 4: One-Page Master Cisco IOS Command Cheat Sheet

### Switches (`SW-HQ1`, `SW-HQ2`, `SW-BR1`, `SW-BR2`)
```ios
show vlan brief                 ! Check VLANs and access ports
show interfaces trunk           ! Check trunk ports & allowed VLANs
show mac address-table          ! Check learned MAC addresses
show interfaces status          ! Check port up/down/disabled & VLAN
show running-config             ! Full switch config
```

### Routers — Interfaces & Routing (`R-HQ1`, `R-HQ2`, `R-BR1`, `R-ISP`)
```ios
show ip interface brief         ! Check all IPs & UP/UP status (incl. sub-interfaces)
show ip route                   ! Check C, L, O, S*, O*E2 routes
show ip ospf neighbor           ! Check OSPF FULL adjacencies
show ip protocols               ! Check OSPF process, networks, AD
show running-config             ! Full router config
```

### Routers — Services & Security
```ios
show ip dhcp binding            ! (R-HQ1, R-BR1) Active DHCP leases
show ip dhcp pool               ! (R-HQ1, R-BR1) DHCP pool utilization
show ip nat translations        ! (R-HQ2) Active PAT inside/outside mappings
show ip nat statistics          ! (R-HQ2) NAT inside/outside interfaces & hit counts
show access-lists               ! (R-BR1, R-HQ1) ACL rules, sequence #s & match counts
show ip interface G0/0.70       ! (R-BR1) Confirm BRANCH-STUDENTS-IN applied inbound
show ip interface G0/0.20       ! (R-HQ1) Confirm ENGINEERING-IN applied inbound
```

### PCs (Command Prompt)
```cmd
ipconfig /all                   ! Check DHCP IP, Mask, Gateway, DNS
ipconfig /release               ! Release DHCP IP
ipconfig /renew                 ! Request fresh DHCP IP
ping <ip-or-domain>             ! Test Layer 3 connectivity
tracert <ip>                    ! Trace every router hop to destination!
nslookup www.cmps301.local      ! Test DNS resolution
arp -a                          ! Check PC's ARP cache
```
