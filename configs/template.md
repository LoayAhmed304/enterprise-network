# Routers:

## Interfaces

| Interface | IP Address  | Subnet Mask     | Description      |
| --------- | ----------- | --------------- | ---------------- |
| G0/0      | 192.168.1.1 | 255.255.255.0   | LAN A            |
| G0/1      | 10.0.0.1    | 255.255.255.252 | Link to Router B |

## Routing

| Protocol | Configuration      |
| -------- | ------------------ |
| OSPF     | Process ID: 1      |
| OSPF     | Area: 0            |
| OSPF     | Router ID: 1.1.1.1 |

## Notes

- Acts as the gateway for LAN A.
- Connected to Router B through G0/1.
