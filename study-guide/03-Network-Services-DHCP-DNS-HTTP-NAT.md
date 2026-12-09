# 03 — Network Services: DHCP, DNS, HTTP & NAT/PAT

> **Owner:** Student 3 — Network Services Engineer (Mostafa Abdalgalel)
> **Devices:** `R-HQ1`, `R-BR1` (DHCP), `R-HQ2` (NAT/PAT), `DNS-WEB`, `ADMIN-WEB`, `INTERNET-SERVER`

---

## 1. DHCP (Dynamic Host Configuration Protocol)

### What Does DHCP Do? (In Simple Terms)
Instead of manually typing IP address, subnet mask, default gateway, and DNS server on all 11 PCs, **DHCP hands them out automatically** when a PC boots up!

### How DHCP Works: The **DORA** Process (TA Favorite Question!)
1. **D — Discover:** PC broadcasts: *"Hello! Does anyone have an IP for me?"* (`Src: 0.0.0.0`, `Dst: 255.255.255.255`, UDP 68 → 67).
2. **O — Offer:** The router (DHCP server) receives the Discover on that VLAN's sub-interface, picks an unused IP from the matching pool (e.g., `192.168.10.21`), and offers it along with mask, gateway, and DNS.
3. **R — Request:** PC replies: *"Great, I accept `192.168.10.21`!"*
4. **A — Acknowledge (ACK):** Router confirms the lease and records it in its DHCP binding table!

### Why Do We Exclude `.1 – .20` in Every DHCP Subnet?
Because we need to **reserve static IPs** for network infrastructure and servers so DHCP NEVER accidentally hands out the router's gateway IP (`.1`) or a server's static IP (`ADMIN-WEB` = `192.168.10.10`) to a random PC, which would cause an **IP conflict**!
- Because `.1 – .20` are excluded, every PC automatically gets an IP starting at **`.21`** (e.g., `192.168.10.21`, `192.168.10.22`, etc.).

### Why Did We Put HQ Pools on `R-HQ1` and Branch Pools on `R-BR1`? (And No `ip helper-address` Needed!)
DHCP Discover is a **Layer 2/Layer 3 broadcast**, and routers **block broadcasts** by default.
- Because `R-HQ1` is directly connected to VLANs 10, 20, 30, putting the HQ DHCP pools on `R-HQ1` means `R-HQ1` receives the broadcasts directly!
- Because `R-BR1` is directly connected to VLANs 60, 70, putting the Branch DHCP pools on `R-BR1` means `R-BR1` receives them directly!
- **Bonus TA question:** *"What if ALL DHCP pools were only on `R-HQ1`?"* → Then `R-BR1` would need `ip helper-address <R-HQ1-IP>` on `G0/0.60` and `G0/0.70` to act as a **DHCP Relay Agent** and forward broadcasts as unicast to `R-HQ1`!

### All 5 DHCP Pools in Our Project

| Router | Pool Name | VLAN | Network | Gateway (`default-router`) | DNS (`dns-server`) | Excluded Range |
|---|---|---|---|---|---|---|
| `R-HQ1` | `HQ-ADMIN` | 10 | `192.168.10.0/24` | `192.168.10.1` | `192.168.50.10` | `.10.1 – .10.20` |
| `R-HQ1` | `HQ-ENGINEERING` | 20 | `192.168.20.0/24` | `192.168.20.1` | `192.168.50.10` | `.20.1 – .20.20` |
| `R-HQ1` | `HQ-IT` | 30 | `192.168.30.0/24` | `192.168.30.1` | `192.168.50.10` | `.30.1 – .30.20` |
| `R-BR1` | `BRANCH-STAFF` | 60 | `192.168.60.0/24` | `192.168.60.1` | `192.168.50.10` | `.60.1 – .60.20` |
| `R-BR1` | `BRANCH-STUDENTS` | 70 | `192.168.70.0/24` | `192.168.70.1` | `192.168.50.10` | `.70.1 – .70.20` |

> *(Notice VLAN 50 `SERVERS` has NO DHCP pool because `DNS-WEB` uses a **static IP** `192.168.50.10`!)*

### Exact IOS Commands (Example: `R-HQ1`)
```ios
ip dhcp excluded-address 192.168.10.1 192.168.10.20
ip dhcp excluded-address 192.168.20.1 192.168.20.20
ip dhcp excluded-address 192.168.30.1 192.168.30.20

ip dhcp pool HQ-ADMIN
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 192.168.50.10

ip dhcp pool HQ-ENGINEERING
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
 dns-server 192.168.50.10

ip dhcp pool HQ-IT
 network 192.168.30.0 255.255.255.0
 default-router 192.168.30.1
 dns-server 192.168.50.10
```
*(Same pattern on `R-BR1` for `BRANCH-STAFF` and `BRANCH-STUDENTS`.)*

### DHCP Verification Commands
- On Router: `show ip dhcp binding` (shows every leased IP + client MAC address!)
- On Router: `show ip dhcp pool` (shows pool stats & leased count)
- On PC Command Prompt: `ipconfig /all` (shows IP, Mask, Gateway, and DNS `192.168.50.10`)

---

## 2. DNS & HTTP Servers

### What Does DNS Do?
**DNS (Domain Name System)** is the phonebook of the network — it translates human-friendly domain names (like `www.cmps301.local`) into IP addresses (`192.168.50.10`) using **port 53** (mainly UDP, and TCP for large responses/zone transfers).

### What Does HTTP Do?
**HTTP (Hypertext Transfer Protocol)** delivers web pages from web servers to browsers using **TCP port 80**.

### Our 3 Static Servers

1. **`DNS-WEB` (VLAN 50 — Internal Portal + DNS Server)**
   - **Static IP:** `192.168.50.10 /24`, **Gateway:** `192.168.50.1`
   - **DNS Service (ON) — 3 A-Records:**
     | Domain Name | Type | Resolves To |
     |---|---|---|
     | `www.cmps301.local` | A Record | `192.168.50.10` (`DNS-WEB`) |
     | `dns.cmps301.local` | A Record | `192.168.50.10` (`DNS-WEB`) |
     | `www.admin.local` | A Record | `192.168.10.10` (`ADMIN-WEB`) |
   - **HTTP Service (ON):** `index.html` displays:
     > `CMPS301 Engineering Corporation`
     > `Internal Network Web Portal`

2. **`ADMIN-WEB` (VLAN 10 — Internal Admin Server)**
   - **Static IP:** `192.168.10.10 /24`, **Gateway:** `192.168.10.1`
   - **HTTP Service (ON):** Accessed via `http://www.admin.local` or `http://192.168.10.10`.
   - *(Protected by ACLs: `BRANCH-STUDENTS` cannot reach it at all; `ENGINEERING` can ping it, but CANNOT access HTTP port 80!)*

3. **`INTERNET-SERVER` (External Network behind `R-ISP`)**
   - **Static IP:** `198.51.100.10 /24`, **Gateway:** `198.51.100.1`
   - **HTTP Service (ON):** `index.html` displays:
     > `CMPS301 External Internet Server`

### DNS & HTTP Verification
- On PC Command Prompt: `nslookup www.cmps301.local` → returns `192.168.50.10`
- On PC Command Prompt: `nslookup www.admin.local` → returns `192.168.10.10`
- On PC Web Browser: open `http://www.cmps301.local`, `http://www.admin.local`, and `http://198.51.100.10`

---

## 3. NAT / PAT (Port Address Translation / NAT Overload)

### Why Do We Need NAT/PAT? (Explain Like This to the TA!)
All our internal subnets (`192.168.10.0` – `192.168.70.0`) use **RFC 1918 Private IP addresses**. Private IPs **cannot be routed on the public Internet**.
We only have **ONE public IP address** on our edge router `R-HQ2`'s ISP-facing interface (`G0/2` = **`203.0.113.2`**).

**PAT (also called NAT Overload)** solves this by letting **ALL internal PCs and servers across all 6 subnets share that single public IP (`203.0.113.2`)** at the same time!

### How Does `R-HQ2` Tell Multiple PCs Apart If They All Share `203.0.113.2`?
**By using unique TCP/UDP Source Port Numbers!**
Example: Suppose `HQ-PC1` and `BR-PC3` BOTH open `http://198.51.100.10` at the exact same second:

| Protocol | Inside Local (Private PC IP:Port) | Inside Global (Public Router IP:Port) | Outside Global (Internet Server:Port) |
|---|---|---|---|
| `tcp` | `192.168.10.21:1025` (`HQ-PC1`) | **`203.0.113.2:1025`** | `198.51.100.10:80` |
| `tcp` | `192.168.70.21:1025` (`BR-PC3`) | **`203.0.113.2:1026`** *(different port!)* | `198.51.100.10:80` |

When the reply arrives at `203.0.113.2:1026`, `R-HQ2` checks its NAT table and knows *"port 1026 belongs to `BR-PC3` (`192.168.70.21`)!"*

### Know These 4 NAT Terms (Classic Exam & TA Question!)
- **Inside Local:** The private IP of our internal PC (`192.168.10.21`).
- **Inside Global:** The public IP representing our internal PC on the Internet (`203.0.113.2`).
- **Outside Local / Outside Global:** The public IP of the external server (`198.51.100.10`).

### Exact PAT Configuration on `R-HQ2`
```ios
! 1. Define which internal networks are allowed to be translated (Standard ACL)
access-list 1 permit 192.168.10.0 0.0.0.255
access-list 1 permit 192.168.20.0 0.0.0.255
access-list 1 permit 192.168.30.0 0.0.0.255
access-list 1 permit 192.168.50.0 0.0.0.255
access-list 1 permit 192.168.60.0 0.0.0.255
access-list 1 permit 192.168.70.0 0.0.0.255

! 2. Mark Inside vs Outside interfaces
interface G0/0
 ip nat inside
interface G0/1
 ip nat inside
interface G0/2
 ip nat outside

! 3. Enable PAT (note the keyword "overload"!)
ip nat inside source list 1 interface G0/2 overload
```

### NAT/PAT Verification Commands (on `R-HQ2`)
- `show ip nat translations` → Shows active translations (run right after opening `http://198.51.100.10` or pinging it from a PC!).
- `show ip nat statistics` → Shows total active translations, inside interfaces (`G0/0`, `G0/1`), outside interface (`G0/2`), and **Hits** vs **Misses**.

---

## 4. Likely TA Questions on Part 3

1. **Q: Why does `show ip nat translations` sometimes look empty?**
   - **A:** Because PAT translations are **dynamic** and time out after inactivity! Generate traffic first (e.g., open `http://198.51.100.10` from `HQ-PC1`), then immediately run `show ip nat translations`.
2. **Q: What happens if you forget the word `overload` in `ip nat inside source list 1 interface G0/2 overload`?**
   - **A:** Only **one** internal host could translate to `203.0.113.2` at a time (1-to-1 dynamic NAT instead of many-to-1 PAT), so a second PC trying to reach the Internet simultaneously would fail!
3. **Q: Why do `ADMIN-WEB` and `DNS-WEB` use static IPs instead of DHCP?**
   - **A:** Because clients and DNS records depend on servers ALWAYS having the exact same IP address (`192.168.50.10` and `192.168.10.10`). If a server's IP changed via DHCP, DNS and bookmarks would break!
4. **Q: Why must BOTH `G0/0` AND `G0/1` be marked `ip nat inside` on `R-HQ2`?**
   - **A:** Because HQ traffic arrives on `G0/0` (from `R-HQ1`) and Branch traffic arrives on `G0/1` (from `R-BR1`). If you forgot `ip nat inside` on `G0/1`, HQ would reach the Internet, but Branch wouldn't!
