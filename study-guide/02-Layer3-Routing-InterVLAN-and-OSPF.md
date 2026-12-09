# 02 — Layer 3: Router-on-a-Stick, WAN Links, OSPF & Default Route

> **Owner:** Student 2 — Routing Engineer (Antonious)
> **Devices:** `R-HQ1`, `R-HQ2`, `R-BR1`, `R-ISP` (all Cisco 2911 routers)

---

## 1. Core Concepts Explained Simply

### A. What is Router-on-a-Stick (Inter-VLAN Routing)?
Devices in different VLANs (like VLAN 10 `ADMIN` and VLAN 20 `ENGINEERING`) **cannot talk to each other directly** through a Layer 2 switch. They need a Layer 3 **router** to forward packets from one subnet to another.

Instead of wasting 4 physical router ports and 4 cables from `R-HQ1` to `SW-HQ1`, we use **1 single physical cable** (`R-HQ1 G0/0` ↔ `SW-HQ1 G0/1` configured as a **trunk**) and split `G0/0` logically into **virtual sub-interfaces**:
- `G0/0.10` → tagged with **802.1Q VLAN 10** → IP `192.168.10.1/24`
- `G0/0.20` → tagged with **802.1Q VLAN 20** → IP `192.168.20.1/24`
- `G0/0.30` → tagged with **802.1Q VLAN 30** → IP `192.168.30.1/24`
- `G0/0.50` → tagged with **802.1Q VLAN 50** → IP `192.168.50.1/24`

**How a ping from `HQ-PC1` (VLAN 10) to `HQ-PC3` (VLAN 20) works:**
1. `HQ-PC1` (`192.168.10.21`) sends the packet to its default gateway `192.168.10.1` (`R-HQ1 G0/0.10`).
2. `SW-HQ1` tags it with **VLAN 10** and sends it UP the trunk to `R-HQ1 G0/0`.
3. `R-HQ1` strips the VLAN 10 tag, looks up `192.168.20.x` in its routing table → sees it is directly connected on `G0/0.20`.
4. `R-HQ1` tags the packet with **VLAN 20** and sends it BACK DOWN the exact same physical cable (`G0/0`) to `SW-HQ1`!
5. `SW-HQ1` strips the VLAN 20 tag and delivers it to `HQ-PC3` on `Fa0/3`.

*(Because traffic goes up and down the same single physical cable like a lollipop/stick, it's called **Router-on-a-Stick**!)*

> **CRITICAL RULE:** The physical parent interface (`G0/0`) has **NO IP address**, only `no shutdown`. If you forget `no shutdown` on `G0/0`, ALL sub-interfaces stay `administratively down`!

---

### B. Why Do WAN Links Use `/30` Subnets?
A point-to-point link between two routers only needs **2 IP addresses** (one for each router).
- Mask `/30` = `255.255.255.252` → has 2 host bits → $2^2 - 2 = 2$ usable host IPs!
- No IPs are wasted!

Look at our 3 WAN `/30` links:

| WAN Network | Mask | Usable IPs | Broadcast | Router Interfaces |
|---|---|---|---|---|
| `10.0.0.0/30` | `255.255.255.252` | `.1` and `.2` | `10.0.0.3` | `R-HQ2 G0/1` (`10.0.0.1`) ↔ `R-BR1 G0/1` (`10.0.0.2`) |
| `10.0.0.4/30` | `255.255.255.252` | `.5` and `.6` | `10.0.0.7` | `R-HQ1 G0/1` (`10.0.0.5`) ↔ `R-HQ2 G0/0` (`10.0.0.6`) |
| `203.0.113.0/30` | `255.255.255.252` | `.1` and `.2` | `203.0.113.3` | `R-ISP G0/0` (`203.0.113.1`) ↔ `R-HQ2 G0/2` (`203.0.113.2`) |

---

### C. What is OSPF (Open Shortest Path First)?
By default, a router ONLY knows about networks **directly connected** to its own interfaces (marked `C` and `L` in `show ip route`).
- `R-HQ1` knows VLANs 10, 20, 30, 50 and `10.0.0.4/30` — it has NO IDEA where Branch VLANs 60 and 70 are!
- `R-BR1` knows VLANs 60, 70 and `10.0.0.0/30` — it has NO IDEA where HQ VLANs 10, 20, 30, 50 are!

Instead of manually typing dozens of static routes, we run **OSPF** (a link-state dynamic routing protocol):
1. **Hello Packets:** Routers running OSPF send periodic Hello packets on OSPF-enabled interfaces to discover neighbors and form **FULL adjacencies**.
   - `R-HQ1` becomes neighbor with `R-HQ2`.
   - `R-BR1` becomes neighbor with `R-HQ2`.
2. **LSAs (Link-State Advertisements):** Neighbors exchange maps of their connected networks.
3. **SPF (Dijkstra's Algorithm):** Every router computes the shortest path (lowest **cost**, based on link bandwidth) to every network and installs them in the routing table marked with **`O`** (OSPF).

**Key OSPF Details in Our Project:**
- **OSPF Process ID:** `1` (`router ospf 1`) — locally significant on each router.
- **OSPF Area:** `Area 0` (the backbone area — single-area OSPF).
- **Wildcard Masks** (the inverse of the subnet mask: `255.255.255.255 - subnet mask`):
  - For `/24` (`255.255.255.0`) → wildcard is **`0.0.0.255`**
  - For `/30` (`255.255.255.252`) → wildcard is **`0.0.0.3`**
- **Who participates in OSPF?** ONLY the 3 internal enterprise routers: **`R-HQ1`, `R-HQ2`, `R-BR1`**.
- **Why is `R-ISP` NOT in OSPF?** Because in real life, an ISP is a completely separate external organization! You NEVER share your internal OSPF routing table with an ISP, and you do NOT advertise `203.0.113.0/30` into internal OSPF.

---

### D. Default Route & `default-information originate`
Internal routers (`R-HQ1` and `R-BR1`) need to reach the Internet (`198.51.100.10`), which is NOT in OSPF.

How we solved this cleanly in 2 steps:
1. On edge router **`R-HQ2`**, we add a **static default route** (Gateway of Last Resort):
   ```ios
   ip route 0.0.0.0 0.0.0.0 203.0.113.1
   ```
   *(Meaning: "For ANY IP address not in my routing table, send it to `R-ISP` at `203.0.113.1`!")*
   This appears as **`S* 0.0.0.0/0`** on `R-HQ2`.
2. Inside `router ospf 1` on **`R-HQ2`**, we add:
   ```ios
   default-information originate
   ```
   *(Meaning: "Automatically advertise my default route to all OSPF neighbors!")*
   Now `R-HQ1` and `R-BR1` automatically learn **`O*E2 0.0.0.0/0`** pointing toward `R-HQ2`! We don't need manual static routes on `R-HQ1` or `R-BR1`.
3. On **`R-ISP`**, we add a return route back to `R-HQ2` (`ip route 0.0.0.0 0.0.0.0 203.0.113.2`) so reply traffic from `INTERNET-SERVER` knows how to reach `R-HQ2` (though `203.0.113.2` is directly connected on `G0/0`, a default/static route ensures any routed replies back toward the enterprise work cleanly).

---

## 2. Exact Router Configurations (Routing Part)

### `R-HQ1`
```ios
interface G0/0
 no shutdown
!
interface G0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface G0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
interface G0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
interface G0/0.50
 encapsulation dot1Q 50
 ip address 192.168.50.1 255.255.255.0
!
interface G0/1
 ip address 10.0.0.5 255.255.255.252
 no shutdown
!
router ospf 1
 network 192.168.10.0 0.0.0.255 area 0
 network 192.168.20.0 0.0.0.255 area 0
 network 192.168.30.0 0.0.0.255 area 0
 network 192.168.50.0 0.0.0.255 area 0
 network 10.0.0.4 0.0.0.3 area 0
```

### `R-HQ2` (Enterprise Edge Router)
```ios
interface G0/0
 ip address 10.0.0.6 255.255.255.252
 no shutdown
interface G0/1
 ip address 10.0.0.1 255.255.255.252
 no shutdown
interface G0/2
 ip address 203.0.113.2 255.255.255.252
 no shutdown
!
ip route 0.0.0.0 0.0.0.0 203.0.113.1
!
router ospf 1
 network 10.0.0.4 0.0.0.3 area 0
 network 10.0.0.0 0.0.0.3 area 0
 default-information originate
```

### `R-BR1` (Branch Router)
```ios
interface G0/0
 no shutdown
!
interface G0/0.60
 encapsulation dot1Q 60
 ip address 192.168.60.1 255.255.255.0
interface G0/0.70
 encapsulation dot1Q 70
 ip address 192.168.70.1 255.255.255.0
!
interface G0/1
 ip address 10.0.0.2 255.255.255.252
 no shutdown
!
router ospf 1
 network 192.168.60.0 0.0.0.255 area 0
 network 192.168.70.0 0.0.0.255 area 0
 network 10.0.0.0 0.0.0.3 area 0
```

### `R-ISP` (External ISP Router — No OSPF!)
```ios
interface G0/0
 ip address 203.0.113.1 255.255.255.252
 no shutdown
interface G0/1
 ip address 198.51.100.1 255.255.255.0
 no shutdown
!
ip route 0.0.0.0 0.0.0.0 203.0.113.2
```

---

## 3. Verification Commands & How to Read Their Output

| Command | What to Look For |
|---|---|
| `show ip interface brief` | All active interfaces & sub-interfaces must be **Status: `up`**, **Protocol: `up`**. |
| `show ip ospf neighbor` | On `R-HQ2`: **2 neighbors** (`R-HQ1` & `R-BR1`) in state **`FULL/DR`** or **`FULL/BDR`**. On `R-HQ1` and `R-BR1`: **1 neighbor** (`R-HQ2`). |
| `show ip route` | Look for codes:<br>• **`C`** = Directly Connected<br>• **`L`** = Local interface IP (`/32`)<br>• **`O`** = Learned via OSPF (e.g., `192.168.60.0/24` on `R-HQ1`)<br>• **`S*`** = Static default route (on `R-HQ2`)<br>• **`O*E2`** = External Type-2 OSPF default route (on `R-HQ1` and `R-BR1`) |
| `show ip protocols` | Shows OSPF Process ID (`1`), Router ID, advertised networks, and Administrative Distance (`110` for OSPF). |

---

## 4. Likely TA Questions on Part 2

1. **Q: What does `O*E2` mean in `show ip route` on `R-HQ1`?**
   - **A:** `O` = learned via OSPF, `*` = candidate default route (`0.0.0.0/0`), `E2` = OSPF External Type 2 route (originated by `R-HQ2` via `default-information originate`).
2. **Q: What is the Administrative Distance (AD) of Connected, Static, and OSPF routes?**
   - **A:** Connected = **0**, Static = **1**, OSPF = **110** (lower AD = more trusted).
3. **Q: Why can't you assign an IP address to a sub-interface before typing `encapsulation dot1Q <vlan>`?**
   - **A:** Cisco IOS requires 802.1Q encapsulation first so the router knows which VLAN tag to associate with that sub-interface's subnet.
4. **Q: Why did we NOT advertise `203.0.113.0/30` in `router ospf 1` on `R-HQ2`?**
   - **A:** Because `G0/2` faces the external ISP (`R-ISP`), which must NOT participate in our internal OSPF process. Traffic to the Internet uses the static default route instead.
5. **Q: Why didn't `R-HQ1` and `R-BR1` form an OSPF neighbor relationship directly with each other?**
   - **A:** Because they are not directly connected! Both connect to `R-HQ2`, so `R-HQ1 ↔ R-HQ2` and `R-BR1 ↔ R-HQ2` are the two OSPF adjacencies. `R-HQ2` shares LSAs between them.
