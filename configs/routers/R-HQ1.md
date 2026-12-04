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

## Notes

- Routing configured by Student 2 (Routing Engineer).
- Provides Router-on-a-Stick inter-VLAN routing for all HQ VLANs (10, 20, 30, 50).
- G0/0 acts as trunk link to SW-HQ1 G0/1.
- Each sub-interface encapsulates 802.1Q for the respective VLAN.
- Participates in OSPF Area 0 with R-HQ2.
- DHCP configured by Mostafa Abdalgalel (Student 3, Network Services Engineer).
- The VLAN 10 exclusion reserves the static address for ADMIN-WEB. DNS-WEB uses a static address in VLAN 50.
