# R-BR1

## Interfaces

| Interface | IP Address      | Subnet Mask     | Connected To | Description                      |
|-----------|----------------|-----------------|--------------|----------------------------------|
| G0/0      | -              | -               | SW-BR1       | Trunk (no IP on physical)        |
| G0/0.60   | 192.168.60.1   | 255.255.255.0   | SW-BR1       | VLAN 60 BRANCH-STAFF Gateway     |
| G0/0.70   | 192.168.70.1   | 255.255.255.0   | SW-BR1       | VLAN 70 BRANCH-STUDENTS Gateway  |
| G0/1      | 10.0.0.2       | 255.255.255.252 | R-HQ2 G0/1   | WAN link to R-HQ2                |

## Routing

| Protocol | Configuration                   |
|----------|---------------------------------|
| OSPF     | Process ID: 1                   |
| OSPF     | Area: 0                         |
| OSPF     | Network: 192.168.60.0/24 area 0 |
| OSPF     | Network: 192.168.70.0/24 area 0 |
| OSPF     | Network: 10.0.0.0/30 area 0     |

## DHCP

| Pool | VLAN | Network | Default Gateway | DNS Server | Excluded Addresses |
| ---- | ---- | ------- | --------------- | ---------- | ------------------ |
| `BRANCH-STAFF` | 60 | 192.168.60.0/24 | 192.168.60.1 | 192.168.50.10 | 192.168.60.1–192.168.60.20 |
| `BRANCH-STUDENTS` | 70 | 192.168.70.0/24 | 192.168.70.1 | 192.168.50.10 | 192.168.70.1–192.168.70.20 |

## Notes

- Routing configured by Student 2 (Routing Engineer).
- Provides Router-on-a-Stick inter-VLAN routing for Branch VLANs (60, 70).
- G0/0 acts as trunk link to SW-BR1 G0/1.
- Each sub-interface encapsulates 802.1Q for the respective VLAN.
- Participates in OSPF Area 0 with R-HQ2.
- Learns default route dynamically from R-HQ2 via OSPF.
- DHCP configured by Mostafa Abdalgalel (Student 3, Network Services Engineer).
