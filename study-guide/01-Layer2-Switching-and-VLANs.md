# 01 — Layer 2: Physical Topology, Switching, VLANs & Trunking

> **Owner:** Student 1 — Network Infrastructure Engineer (Loay)
> **Devices:** `SW-HQ1`, `SW-HQ2`, `SW-BR1`, `SW-BR2` (all Cisco 2960 switches)

---

## 1. Core Concepts Explained Simply

### What does a Switch do? (MAC Address Learning)
A switch operates at **Layer 2 (Data Link Layer)** and uses **MAC addresses** (hardware addresses burned into network cards) to forward frames inside a LAN.

How a switch learns MAC addresses:
1. When a switch boots up, its **MAC Address Table** is empty.
2. When `HQ-PC1` sends a frame into port `Fa0/1`, the switch reads the **Source MAC** and records: `MAC of HQ-PC1 → Fa0/1`.
3. Next, it checks the **Destination MAC**:
   - **Known** (in table): forwards the frame **only** out that specific port (unicast).
   - **Unknown** (or broadcast like ARP `FF:FF:FF:FF:FF:FF`): **floods** the frame out every port **in the same VLAN** except the port it came in on.

### What is a VLAN (Virtual LAN)?
Normally, all 24 ports on one switch belong to one single **broadcast domain** (VLAN 1). Anyone can see everyone else's broadcasts, and everyone shares the same subnet.

A **VLAN** logically slices physical switches into multiple separate virtual switches!
- **Why we use VLANs in Engineering Corporation:**
  1. **Security & Isolation:** `ADMIN` (VLAN 10), `ENGINEERING` (VLAN 20), `IT` (VLAN 30), and `SERVERS` (VLAN 50) are separated so we can control traffic between them with router ACLs.
  2. **Smaller Broadcast Domains:** Broadcast traffic (like ARP or DHCP Discover) in VLAN 10 stays inside VLAN 10 and doesn't bother VLAN 20 or 30.
  3. **Flexibility across switches:** `HQ-PC3` (on `SW-HQ1`) and `HQ-PC5` (on `SW-HQ2`) are on **different physical switches**, yet both are in **VLAN 20 (`ENGINEERING`)** so they act like they're plugged into the same switch!

### Access Port vs. Trunk Port (SUPER IMPORTANT for TA!)

| Feature | Access Port | Trunk Port |
|---|---|---|
| **Connects to** | End devices (PCs, Servers) | Switches or Routers (Router-on-a-Stick) |
| **Carries how many VLANs?** | **1 VLAN only** | **Multiple VLANs** at the same time |
| **802.1Q VLAN Tagging?** | **Untagged** (PCs don't understand VLAN tags) | **Tagged** (adds a 4-byte 802.1Q header with the VLAN ID) |
| **IOS Commands** | `switchport mode access`<br>`switchport access vlan 10` | `switchport mode trunk` |

> **Simple analogy:**
> - An **Access Port** is a single-lane driveway leading to one house (one VLAN).
> - A **Trunk Port** is a multi-lane highway carrying cars from different neighborhoods (multiple VLANs) between two switches or to a router. Each car wears a color sticker (**802.1Q tag**) saying which VLAN it belongs to!

---

## 2. Our Exact Switch Connections & VLAN Assignments

### Headquarters — `SW-HQ1`

| Port | Mode | VLAN | Connected To |
|---|---|---|---|
| `Fa0/1` | Access | 10 (`ADMIN`) | `HQ-PC1` |
| `Fa0/2` | Access | 10 (`ADMIN`) | `HQ-PC2` |
| `Fa0/3` | Access | 20 (`ENGINEERING`) | `HQ-PC3` |
| `Fa0/4` | Access | 30 (`IT`) | `HQ-PC4` |
| `Fa0/5` | Access | 10 (`ADMIN`) | `ADMIN-WEB` |
| **`G0/1`** | **Trunk** | All HQ VLANs (10, 20, 30, 50) | `R-HQ1 G0/0` |
| **`G0/2`** | **Trunk** | All HQ VLANs (10, 20, 30, 50) | `SW-HQ2 G0/1` |

### Headquarters — `SW-HQ2`

| Port | Mode | VLAN | Connected To |
|---|---|---|---|
| `Fa0/1` | Access | 20 (`ENGINEERING`) | `HQ-PC5` |
| `Fa0/2` | Access | 30 (`IT`) | `HQ-PC6` |
| `Fa0/3` | Access | 30 (`IT`) | `HQ-PC7` |
| `Fa0/4` | Access | 50 (`SERVERS`) | `DNS-WEB` |
| **`G0/1`** | **Trunk** | All HQ VLANs (10, 20, 30, 50) | `SW-HQ1 G0/2` |

### Branch Office — `SW-BR1`

| Port | Mode | VLAN | Connected To |
|---|---|---|---|
| `Fa0/1` | Access | 60 (`BRANCH-STAFF`) | `BR-PC1` |
| `Fa0/2` | Access | 60 (`BRANCH-STAFF`) | `BR-PC2` |
| **`G0/1`** | **Trunk** | All Branch VLANs (60, 70) | `R-BR1 G0/0` |
| **`G0/2`** | **Trunk** | All Branch VLANs (60, 70) | `SW-BR2 G0/1` |

### Branch Office — `SW-BR2`

| Port | Mode | VLAN | Connected To |
|---|---|---|---|
| `Fa0/1` | Access | 70 (`BRANCH-STUDENTS`) | `BR-PC3` |
| `Fa0/2` | Access | 70 (`BRANCH-STUDENTS`) | `BR-PC4` |
| **`G0/1`** | **Trunk** | All Branch VLANs (60, 70) | `SW-BR1 G0/2` |

> **Notice why `SW-HQ1` needs VLAN 50 created on it even though no PC on `SW-HQ1` is in VLAN 50!**
> Because `DNS-WEB` (VLAN 50) sits on `SW-HQ2`, and its traffic has to cross `SW-HQ1` to reach `R-HQ1`! If VLAN 50 doesn't exist in `SW-HQ1`'s VLAN database, `SW-HQ1` will drop VLAN 50 frames! Same thing for `SW-BR1`: it MUST have VLAN 70 created in its VLAN database so `SW-BR2`'s VLAN 70 traffic can pass through `SW-BR1` to `R-BR1`.

---

## 3. Exact Cisco IOS Commands (How Switches Are Configured)

### Example: Configuring `SW-HQ1`
```ios
enable
configure terminal
hostname SW-HQ1

! 1. Create all HQ VLANs (including VLAN 50 so trunk can carry it!)
vlan 10
 name ADMIN
vlan 20
 name ENGINEERING
vlan 30
 name IT
vlan 50
 name SERVERS
exit

! 2. Assign Access Ports
interface range Fa0/1 - 2
 switchport mode access
 switchport access vlan 10
exit

interface Fa0/3
 switchport mode access
 switchport access vlan 20
exit

interface Fa0/4
 switchport mode access
 switchport access vlan 30
exit

interface Fa0/5
 switchport mode access
 switchport access vlan 10
exit

! 3. Configure Trunk Ports (to R-HQ1 and SW-HQ2)
interface range G0/1 - 2
 switchport mode trunk
exit

end
write memory
```

### Example: Configuring `SW-BR1`
```ios
enable
configure terminal
hostname SW-BR1

vlan 60
 name BRANCH-STAFF
vlan 70
 name BRANCH-STUDENTS
exit

interface range Fa0/1 - 2
 switchport mode access
 switchport access vlan 60
exit

interface range G0/1 - 2
 switchport mode trunk
exit

end
write memory
```

> **Note about Cisco 2960 switches:** The 2960 only supports **802.1Q** trunking, so you do NOT type `switchport trunk encapsulation dot1q` (that's only for older/L3 switches like 3560). On a 2960, `switchport mode trunk` is all you need!

---

## 4. Verification Commands (Know These by Heart!)

| Command | What It Shows | What to Check |
|---|---|---|
| `show vlan brief` | All VLANs and which access ports belong to them | Are VLANs 10/20/30/50 (or 60/70) `active`? Are all PCs/servers in the right VLAN? *(Note: Trunk ports do NOT show up here!)* |
| `show interfaces trunk` | All active trunk links, encapsulation (`802.1q`), native VLAN (`1`), and allowed VLANs | Are `G0/1` and `G0/2` listed as `trunking`? Are all required VLANs allowed & forwarding? |
| `show mac address-table` | Learned MAC addresses, their VLAN, and switch port | Proves Layer 2 MAC learning is working! |
| `show interfaces status` | Port status (`connected`, `notconnect`, `disabled`), VLAN, speed/duplex | Quickly spot a shut-down (`disabled`) port or wrong VLAN! |

---

## 5. Likely TA Questions & Live Tasks on Part 1

1. **Q: Why don't `G0/1` and `G0/2` appear in `show vlan brief`?**
   - **A:** Because `show vlan brief` only displays **access ports**. Trunk ports carry multiple VLANs and are shown in `show interfaces trunk`.
2. **Q: Can `HQ-PC1` (VLAN 10) ping `HQ-PC3` (VLAN 20) using ONLY the switch, if `R-HQ1` is disconnected?**
   - **A:** **No!** VLANs are separate Layer 2 broadcast domains and separate Layer 3 subnets. Communication between different VLANs ALWAYS requires a Layer 3 device (our router `R-HQ1`).
3. **Q: What happens if someone accidentally sets `SW-HQ1 G0/1` (to `R-HQ1`) to `switchport mode access` instead of `trunk`?**
   - **A:** The link stops carrying 802.1Q tagged frames, so ALL HQ VLANs lose connectivity to their default gateway `R-HQ1`, DHCP stops working for HQ, and inter-VLAN + WAN traffic dies.
4. **Q: What cable type did we use between all Ethernet devices?**
   - **A:** Copper Straight-Through cables (modern Cisco switches support Auto-MDIX, and the project spec specifically asks for Copper Straight-Through).
5. **Live Task Idea:** *"Move `HQ-PC4` from VLAN 30 to VLAN 20 temporarily."*
   - Fix: Go to `SW-HQ1` → `conf t` → `int Fa0/4` → `switchport access vlan 20` → verify with `show vlan brief`, then release/renew DHCP on `HQ-PC4`!
