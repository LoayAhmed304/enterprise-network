# Enterprise Network Simulation

A complete multi-site enterprise network built in **Cisco Packet Tracer 9.0** for **CMPS301 (Computer Networks)** at the Faculty of Engineering, Cairo University.

The network connects a multi-department **Headquarters (HQ)** and a remote **Branch Office** across point-to-point WAN links to a simulated **ISP and External Internet**, integrating VLAN segmentation, dynamic routing, core network services, and ACL-based security policies.

![Packet Tracer Network Topology](images/pkt.png)

## Key Features

- **VLANs & 802.1Q Trunking:** Logical department isolation across 4 Cisco 2960 switches at HQ (`ADMIN`, `ENGINEERING`, `IT`, `SERVERS`) and Branch (`BRANCH-STAFF`, `BRANCH-STUDENTS`).
- **Inter-VLAN & Dynamic Routing:** Router-on-a-Stick gateways and single-area **OSPF (Area 0)** across 3 internal Cisco 2911 routers (`R-HQ1`, `R-HQ2`, `R-BR1`), with default-route propagation to the ISP edge (`R-ISP`).
- **Network Services:** Router-hosted **DHCP** pools, internal **DNS** (`www.cmps301.local`, `www.admin.local`), internal & external **HTTP** web servers, and **PAT (NAT Overload)** on `R-HQ2` for Internet access.
- **Security Policies (ACLs):** Extended Named ACLs placed close to traffic sources to block `BRANCH-STUDENTS` from `ADMIN` and restrict `ENGINEERING` from opening `ADMIN` web services (HTTP port 80) while preserving ICMP and general connectivity.

## Network Subnets

| VLAN | Segment           | Subnet            | Default Gateway | Notes                                  |
| :--- | :---------------- | :---------------- | :-------------- | :------------------------------------- |
| `10` | HQ — Admin        | `192.168.10.0/24` | `192.168.10.1`  | DHCP clients + `ADMIN-WEB` (`.10`)     |
| `20` | HQ — Engineering  | `192.168.20.0/24` | `192.168.20.1`  | DHCP clients (HTTP to Admin blocked)   |
| `30` | HQ — IT           | `192.168.30.0/24` | `192.168.30.1`  | DHCP clients                           |
| `50` | HQ — Servers      | `192.168.50.0/24` | `192.168.50.1`  | Static (`DNS-WEB` at `.10`)            |
| `60` | Branch — Staff    | `192.168.60.0/24` | `192.168.60.1`  | DHCP clients                           |
| `70` | Branch — Students | `192.168.70.0/24` | `192.168.70.1`  | DHCP clients (All IP to Admin blocked) |

## Repository Structure

- `packet-tracer/main.pkt` — Full Packet Tracer topology and device configurations (open with **Cisco Packet Tracer 9.0+**).
- `configs/` — Per-device configuration tables for all routers, switches, servers, and PCs.
- `tests/` — Connectivity matrix, routing, network services, and ACL security test cases.
- `CHANGELOG.txt` — Chronological log of network implementation milestones.
