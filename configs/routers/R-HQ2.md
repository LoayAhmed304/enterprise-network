# R-HQ2

## Interfaces

| Interface | IP Address      | Subnet Mask     | Connected To | Description                 |
|-----------|----------------|-----------------|--------------|-----------------------------|
| G0/0      | 10.0.0.6       | 255.255.255.252 | R-HQ1 G0/1   | WAN link to R-HQ1           |
| G0/1      | 10.0.0.1       | 255.255.255.252 | R-BR1 G0/1   | WAN link to R-BR1           |
| G0/2      | 203.0.113.2    | 255.255.255.252 | R-ISP G0/0   | Uplink to ISP               |

## Routing

| Protocol | Configuration                               |
|----------|--------------------------------------------|
| OSPF     | Process ID: 1                              |
| OSPF     | Area: 0                                    |
| OSPF     | Network: 10.0.0.4/30 area 0                |
| OSPF     | Network: 10.0.0.0/30 area 0                |
| OSPF     | default-information originate              |
| Static   | 0.0.0.0/0 via 203.0.113.1 (default route)   |

## NAT/PAT

| Interface | NAT Role | Connected To |
| --------- | -------- | ------------ |
| G0/0 | Inside | R-HQ1 |
| G0/1 | Inside | R-BR1 |
| G0/2 | Outside | R-ISP |

| Setting | Configuration |
| ------- | ------------- |
| Translation | PAT overload on G0/2 using 203.0.113.2 |
| Source networks | 192.168.10.0/24, 192.168.20.0/24, 192.168.30.0/24, 192.168.50.0/24, 192.168.60.0/24, 192.168.70.0/24 |

## Notes

- Routing configured by Student 2 (Routing Engineer).
- Acts as enterprise WAN/Internet edge router.
- G0/0 and G0/1 participate in internal OSPF Area 0.
- G0/2 (ISP uplink) does not participate in OSPF.
- Propagates default route to R-HQ1 and R-BR1 using `default-information originate`.
- NAT/PAT configured by Mostafa Abdalgalel (Student 3, Network Services Engineer).
