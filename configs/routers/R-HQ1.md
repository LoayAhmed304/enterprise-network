# R-HQ1

## Interfaces

| Interface | IP Address      | Subnet Mask     | Connected To | Description                  |
|-----------|----------------|-----------------|--------------|------------------------------|
| G0/0      | -              | -               | SW-HQ1       | Trunk (no IP on physical)    |
| G0/0.10   | 192.168.10.1   | 255.255.255.0   | SW-HQ1       | VLAN 10 ADMIN Gateway        |
| G0/0.20   | 192.168.20.1   | 255.255.255.0   | SW-HQ1       | VLAN 20 ENGINEERING Gateway  |
| G0/0.30   | 192.168.30.1   | 255.255.255.0   | SW-HQ1       | VLAN 30 IT Gateway           |
| G0/0.50   | 192.168.50.1   | 255.255.255.0   | SW-HQ1       | VLAN 50 SERVERS Gateway      |
| G0/1      | 10.0.0.5       | 255.255.255.252 | R-HQ2 G0/0   | WAN link to R-HQ2            |

## Routing

| Protocol | Configuration                   |
|----------|---------------------------------|
| OSPF     | Process ID: 1                   |
| OSPF     | Area: 0                         |
| OSPF     | Network: 192.168.10.0/24 area 0 |
| OSPF     | Network: 192.168.20.0/24 area 0 |
| OSPF     | Network: 192.168.30.0/24 area 0 |
| OSPF     | Network: 192.168.50.0/24 area 0 |
| OSPF     | Network: 10.0.0.4/30 area 0     |

## DHCP

| Pool | VLAN | Network | Default Gateway | DNS Server | Excluded Addresses |
| ---- | ---- | ------- | --------------- | ---------- | ------------------ |
| `HQ-ADMIN` | 10 | 192.168.10.0/24 | 192.168.10.1 | 192.168.50.10 | 192.168.10.1–192.168.10.20 |
| `HQ-ENGINEERING` | 20 | 192.168.20.0/24 | 192.168.20.1 | 192.168.50.10 | 192.168.20.1–192.168.20.20 |
| `HQ-IT` | 30 | 192.168.30.0/24 | 192.168.30.1 | 192.168.50.10 | 192.168.30.1–192.168.30.20 |

## ACLs

| ACL Name | Type | Interface | Direction |
| -------- | ---- | --------- | --------- |
| `ENGINEERING-IN` | Extended Named | G0/0.20 | Inbound |

### ENGINEERING-IN

| Sequence | Action | Protocol | Source | Destination | Destination Port |
| -------- | ------ | -------- | ------ | ----------- | ---------------- |
| 10 | Deny | TCP | 192.168.20.0/24 | 192.168.10.0/24 | 80 (HTTP) |
| 20 | Permit | IP | 192.168.20.0/24 | 192.168.10.0/24 | Any |
| 30 | Permit | IP | Any | Any | Any |

## Notes

- Routing configured by Student 2 (Routing Engineer).
- Provides Router-on-a-Stick inter-VLAN routing for all HQ VLANs (10, 20, 30, 50).
- G0/0 acts as trunk link to SW-HQ1 G0/1.
- Each sub-interface encapsulates 802.1Q for the respective VLAN.
- Participates in OSPF Area 0 with R-HQ2.
- DHCP configured by Mostafa Abdalgalel (Student 3, Network Services Engineer).
- The VLAN 10 exclusion reserves the static address for ADMIN-WEB. DNS-WEB uses a static address in VLAN 50.
- ACLs configured by Student 4 (Network Security and Testing Engineer).
- ENGINEERING-IN is applied inbound on G0/0.20 to filter traffic originating from VLAN 20.
- Denies HTTP traffic (TCP destination port 80) from ENGINEERING to the ADMIN subnet.
- Permits all other IPv4 communication between ENGINEERING and ADMIN, including ICMP.
- The specific HTTP deny rule precedes the general IP permit rule to ensure correct first-match ACL processing.
- The final permit rule preserves connectivity to other departments and services.
- The extended ACL is placed close to the source to prevent unnecessary forwarding of prohibited traffic.