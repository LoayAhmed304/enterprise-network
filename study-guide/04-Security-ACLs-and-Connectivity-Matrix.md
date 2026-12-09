# 04 — Security: ACLs & The 16-Test Connectivity Matrix

> **Owner:** Student 4 — Network Security & Testing Engineer (Tasneem)
> **Devices:** `R-BR1` (ACL `BRANCH-STUDENTS-IN` on `G0/0.70`), `R-HQ1` (ACL `ENGINEERING-IN` on `G0/0.20`)

---

## 1. ACL Concepts Explained Simply (Must-Know Rules!)

An **ACL (Access Control List)** is a list of `permit` / `deny` firewall rules on a router interface that decides which packets are allowed to pass and which get dropped.

### The 5 Golden Rules of Cisco ACLs (TA WILL Test You on These!)

1. **Standard vs. Extended ACLs:**
   - **Standard ACL** (numbers `1–99`): Filters by **Source IP ONLY**. *(Used by Mostafa for NAT: `access-list 1`.)*
   - **Extended ACL** (numbers `100–199` or **Named Extended**): Filters by **Protocol (IP/TCP/UDP/ICMP) + Source IP + Destination IP + Port (like 80 or 53)**. *(Used by Tasneem for security!)*
2. **Placement Rule:**
   - **Extended ACLs** are placed **as close to the SOURCE as possible** (`inbound` on the source VLAN's gateway sub-interface).
   - **Why?** So forbidden packets are dropped immediately at the first router instead of wasting WAN bandwidth crossing `R-BR1 → R-HQ2 → R-HQ1` just to be dropped at the end!
3. **Top-Down, First-Match Processing:**
   - The router checks rules from top (lowest sequence number: `10`, `20`, `30`...) to bottom.
   - The **VERY FIRST rule that matches** wins, and the router stops checking!
   - Therefore, **more specific rules MUST come BEFORE more general rules!** (e.g., `deny tcp ... eq 80` MUST come BEFORE `permit ip ...`).
4. **Implicit `deny any` at the Bottom:**
   - Every Cisco ACL has an **invisible `deny ip any any`** at the very end!
   - If you only write `deny` rules and forget `permit ip any any` at the end, **ALL traffic gets blocked!**
5. **Direction (`in` vs. `out`):**
   - **`in` (Inbound):** Checks packets **entering** the router interface (e.g., coming FROM VLAN 70 PCs INTO `R-BR1 G0/0.70`).
   - **`out` (Outbound):** Checks packets **leaving** the router interface (e.g., going FROM router OUT to PCs).
   - One ACL per interface, per direction, per protocol.

---

## 2. Our 2 Security ACLs — Line-by-Line Explanation

### ACL #1: `BRANCH-STUDENTS-IN` (on **`R-BR1`**, Interface **`G0/0.70`**, Direction **`in`**)

**Requirements satisfied:**
- Req 1: `BRANCH-STUDENTS` (`192.168.70.0/24`) → `ADMIN` (`192.168.10.0/24`) = **DENY ALL IP**
- Req 2: `BRANCH-STUDENTS` → `DNS-WEB` (`192.168.50.10`) **HTTP (TCP 80)** = **PERMIT**
- Req 3: `BRANCH-STUDENTS` → `DNS-WEB` (`192.168.50.10`) **DNS (UDP & TCP 53)** = **PERMIT**
- Plus: `BRANCH-STUDENTS` must still reach `INTERNET-SERVER` (`198.51.100.10`) and other permitted destinations!

**Exact Configuration on `R-BR1`:**
```ios
ip access-list extended BRANCH-STUDENTS-IN
 10 deny ip 192.168.70.0 0.0.0.255 192.168.10.0 0.0.0.255
 20 permit tcp 192.168.70.0 0.0.0.255 host 192.168.50.10 eq 80
 30 permit udp 192.168.70.0 0.0.0.255 host 192.168.50.10 eq 53
 40 permit tcp 192.168.70.0 0.0.0.255 host 192.168.50.10 eq 53
 50 permit ip any any
exit

interface G0/0.70
 ip access-group BRANCH-STUDENTS-IN in
exit
```

**Why each line is there:**
- **Seq 10:** Blocks ALL traffic (ping/ICMP, HTTP, everything!) from VLAN 70 (`192.168.70.0/24`) to VLAN 10 (`192.168.10.0/24`, including `HQ-PC1`, `HQ-PC2`, and `ADMIN-WEB`). Dropped right at `R-BR1` before even touching the WAN!
- **Seq 20:** Explicitly allows HTTP (TCP port 80) to `DNS-WEB` (`192.168.50.10`) — and gives us visible match counters in `show access-lists`!
- **Seq 30 & 40:** Explicitly allows DNS (both UDP port 53 and TCP port 53) to `DNS-WEB` (`192.168.50.10`). *(Normal DNS queries use UDP 53; larger DNS responses use TCP 53 — permitting both is best practice!)*
- **Seq 50 (`permit ip any any`):** Overrides the invisible implicit `deny any` so `BRANCH-STUDENTS` can still reach `INTERNET-SERVER` (`198.51.100.10`), ping `DNS-WEB`, and use DHCP! *(Wait — what about DHCP from VLAN 70? DHCP Discover has source `0.0.0.0` and destination `255.255.255.255`, which matches `permit ip any any`! If we had written `permit ip 192.168.70.0 0.0.0.255 any` instead of `permit ip any any`, DHCP for `BR-PC3` and `BR-PC4` would have BROKEN! Smart detail to mention if the TA asks!)*

---

### ACL #2: `ENGINEERING-IN` (on **`R-HQ1`**, Interface **`G0/0.20`**, Direction **`in`**)

**Requirements satisfied:**
- Req 4: `ENGINEERING` (`192.168.20.0/24`) → `ADMIN` (`192.168.10.0/24`) = **General IP PERMITTED** (e.g., ICMP ping works!)
- Req 5: `ENGINEERING` (`192.168.20.0/24`) → `ADMIN` (`192.168.10.0/24`) **TCP port 80 (HTTP)** = **DENY**

**Exact Configuration on `R-HQ1`:**
```ios
ip access-list extended ENGINEERING-IN
 10 deny tcp 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255 eq 80
 20 permit ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
 30 permit ip any any
exit

interface G0/0.20
 ip access-group ENGINEERING-IN in
exit
```

**Why the order of Seq 10 and Seq 20 is CRITICAL:**
- If someone swapped Seq 10 and Seq 20 (putting `permit ip` first), then HTTP traffic (which IS IP traffic!) would match `permit ip` FIRST and NEVER reach `deny tcp ... eq 80` — the HTTP block would completely fail!
- Because **Seq 10 (`deny tcp ... eq 80`) comes FIRST**:
  - `HQ-PC3` opening `http://192.168.10.10` (TCP port 80) → hits Seq 10 → **DENIED!**
  - `HQ-PC3` pinging `192.168.10.10` (ICMP) → skips Seq 10 → hits Seq 20 → **PERMITTED!**
  - `HQ-PC3` opening `http://www.cmps301.local` (`192.168.50.10`) or `http://198.51.100.10` → skips Seq 10 & 20 → hits Seq 30 (`permit ip any any`) → **PERMITTED!**

---

## 3. Complete 16-Row Connectivity Matrix (Why Every Single One Passes or Fails!)

| # | Source | Destination | Expected | Why? |
|---|---|---|---|---|
| 1 | `ADMIN` (VLAN 10) | `ENGINEERING` (VLAN 20) | **PASS** | Inter-VLAN routing on `R-HQ1`; no ACL blocks VLAN 10. |
| 2 | `ADMIN` (VLAN 10) | `IT` (VLAN 30) | **PASS** | Inter-VLAN routing on `R-HQ1`. |
| 3 | `ADMIN` (VLAN 10) | `SERVER` (`192.168.50.10`) | **PASS** | Inter-VLAN routing on `R-HQ1`. |
| 4 | `ENGINEERING` (VLAN 20) | `ADMIN` (`192.168.10.10`) | **PASS** | ICMP ping skips Seq 10 (`tcp 80`), matches Seq 20 (`permit ip`) on `ENGINEERING-IN`. |
| 5 | `ENGINEERING` (VLAN 20) | `IT` (VLAN 30) | **PASS** | Skips Seq 10–20, matches Seq 30 (`permit ip any any`) on `ENGINEERING-IN`. |
| 6 | `ENGINEERING` (VLAN 20) | `SERVER` (`192.168.50.10`) | **PASS** | Matches Seq 30 (`permit ip any any`) on `ENGINEERING-IN`. |
| 7 | `IT` (VLAN 30) | `ADMIN` (`192.168.10.10`) | **PASS** | Inter-VLAN routing on `R-HQ1`; no ACL on VLAN 30. |
| 8 | `IT` (VLAN 30) | `ENGINEERING` (VLAN 20) | **PASS** | Inter-VLAN routing on `R-HQ1`. |
| 9 | `IT` (VLAN 30) | `SERVER` (`192.168.50.10`) | **PASS** | Inter-VLAN routing on `R-HQ1`. |
| 10 | `BRANCH-STAFF` (VLAN 60) | `ADMIN` (`192.168.10.10`) | **PASS** | OSPF across WAN (`R-BR1 → R-HQ2 → R-HQ1`); no ACL on VLAN 60. |
| 11 | `BRANCH-STAFF` (VLAN 60) | `SERVER` (`192.168.50.10`) | **PASS** | OSPF across WAN; no ACL on VLAN 60. |
| 12 | `BRANCH-STUDENTS` (VLAN 70) | `ADMIN` (`192.168.10.10`) | **FAIL** | **Blocked by `BRANCH-STUDENTS-IN` Seq 10** (`deny ip 192.168.70.0/24 192.168.10.0/24`) on `R-BR1 G0/0.70 in`! |
| 13 | `BRANCH-STUDENTS` (VLAN 70) | `SERVER` (`http://192.168.50.10`) | **PASS** | **Allowed by `BRANCH-STUDENTS-IN` Seq 20** (`permit tcp ... host 192.168.50.10 eq 80`) + OSPF. |
| 14 | `BRANCH-STUDENTS` (VLAN 70) | `DNS` (`nslookup www.cmps301.local`) | **PASS** | **Allowed by `BRANCH-STUDENTS-IN` Seq 30/40** (`permit udp/tcp ... host 192.168.50.10 eq 53`) + OSPF. |
| 15 | `BRANCH-STUDENTS` (VLAN 70) | `INTERNET-SERVER` (`http://198.51.100.10`) | **PASS** | **Allowed by `BRANCH-STUDENTS-IN` Seq 50** (`permit ip any any`) + OSPF default route + PAT on `R-HQ2`. |
| 16 | `ENGINEERING` (VLAN 20) | `ADMIN` using HTTP (`http://192.168.10.10`) | **FAIL** | **Blocked by `ENGINEERING-IN` Seq 10** (`deny tcp 192.168.20.0/24 192.168.10.0/24 eq 80`) on `R-HQ1 G0/0.20 in`! |

> **Remember:** Only **2 tests** in the entire 16-row matrix are **FAIL**:
> 1. `BRANCH-STUDENTS → ADMIN` (All traffic denied)
> 2. `ENGINEERING → ADMIN via HTTP` (Only TCP port 80 denied — ping STILL passes!)
> And when a test says Expected: **FAIL**, getting a timeout / unreachable IS a **successful** security test!

---

## 4. ACL Verification Commands

| Command | Router | What to Check |
|---|---|---|
| `show access-lists` | `R-BR1`, `R-HQ1` | Shows every ACL name, sequence numbers (`10, 20, ...`), rules, AND **`(X matches)` counters** proving packets actually hit the rules! |
| `show ip interface G0/0.70` | `R-BR1` | Look for line: `Inbound access list is BRANCH-STUDENTS-IN` (confirms it's applied to the right interface and right direction!). |
| `show ip interface G0/0.20` | `R-HQ1` | Look for line: `Inbound access list is ENGINEERING-IN`. |
| `clear access-list counters` | `R-BR1`, `R-HQ1` | Resets match counters to 0 so you can prove live to the TA that a specific test increments a specific rule! |

---

## 5. Likely TA Questions on Part 4

1. **Q: Why did you apply `BRANCH-STUDENTS-IN` on `R-BR1 G0/0.70` inbound instead of `R-HQ1 G0/0.10` outbound?**
   - **A:** Best practice for **extended ACLs** is to place them **closest to the source**. Applying it inbound on `R-BR1 G0/0.70` drops denied traffic immediately at the Branch router instead of letting it cross the WAN link to HQ first.
2. **Q: Why did we use `permit ip any any` at the end of `BRANCH-STUDENTS-IN` instead of `permit ip 192.168.70.0 0.0.0.255 any`?**
   - **A:** Two reasons: (1) It allows **DHCP Discover** packets (`Src 0.0.0.0 → Dst 255.255.255.255`) from VLAN 70 clients to reach `R-BR1`'s DHCP server! If we only permitted `192.168.70.0/24`, DHCP requests (which have source IP `0.0.0.0`) would hit the implicit deny! (2) It cleanly permits all other legitimate traffic (Internet, ICMP to server, etc.).
3. **Q: Why can `HQ-PC3` (Engineering) still resolve `nslookup www.admin.local` even though it cannot open `http://www.admin.local`?**
   - **A:** Because DNS queries go to `DNS-WEB` (`192.168.50.10`, VLAN 50), which IS permitted! The ACL only blocks **TCP port 80** going to `192.168.10.0/24` (VLAN 10). So DNS resolves `www.admin.local` → `192.168.10.10`, and then the HTTP connection to `192.168.10.10:80` gets dropped by `ENGINEERING-IN` Seq 10!
4. **Q: How do you edit a single line in a Named Extended ACL without deleting the whole ACL?**
   - **A:** Use sequence numbers!
     ```ios
     ip access-list extended ENGINEERING-IN
      no 10
      10 deny tcp ...
     ```
     (That's the big advantage of **Named ACLs** over old Numbered ACLs!)
