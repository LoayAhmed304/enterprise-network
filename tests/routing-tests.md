# Routing Test Cases (Member 2)

| Test ID | Device | Command | Description | Expected Result |
| ------- | ------ | ------- | ----------- | --------------- |
| RT-001  | R-HQ1  | `ping 10.0.0.6` | WAN link: R-HQ1 pings R-HQ2 over point-to-point link | Pass |
| RT-002  | R-HQ2  | `ping 10.0.0.2` | WAN link: R-HQ2 pings R-BR1 over WAN link | Pass |
| RT-003  | R-HQ2  | `ping 203.0.113.1` | ISP link: R-HQ2 pings R-ISP over ISP uplink | Pass |
| RT-004  | R-ISP  | `ping 203.0.113.2` | ISP link: R-ISP pings R-HQ2 over ISP uplink | Pass |
| RT-005  | R-HQ1  | `show ip interface brief` | Router-on-a-Stick: verify sub-interfaces (.10, .20, .30, .50) are UP/UP | Pass |
| RT-006  | R-BR1  | `show ip interface brief` | Router-on-a-Stick: verify sub-interfaces (.60, .70) are UP/UP | Pass |
| RT-007  | R-HQ1  | `show ip ospf neighbor` | OSPF adjacency: verify full neighbor state with R-HQ2 (10.0.0.6) | Pass |
| RT-008  | R-HQ2  | `show ip ospf neighbor` | OSPF adjacency: verify full neighbor states with R-HQ1 and R-BR1 | Pass |
| RT-009  | R-HQ1  | `show ip route ospf` | Dynamic routing: verify Branch subnets (192.168.60.0 & .70.0) learned via OSPF | Pass |
| RT-010  | R-BR1  | `show ip route ospf` | Dynamic routing: verify HQ subnets (192.168.10.0, .20.0, .30.0, .50.0) learned via OSPF | Pass |
| RT-011  | R-HQ2  | `show ip route ospf` | Dynamic routing: verify all HQ and Branch subnets present in routing table | Pass |
| RT-012  | R-HQ2  | `show ip route static` | Default route: verify static route `0.0.0.0/0` via 203.0.113.1 is active (S*) | Pass |
| RT-013  | R-HQ1  | `show ip route` | Default route propagation: verify `0.0.0.0/0` learned via OSPF (O*E2) | Pass |
| RT-014  | R-BR1  | `show ip route` | Default route propagation: verify `0.0.0.0/0` learned via OSPF (O*E2) | Pass |
| RT-015  | R-BR1  | `ping 192.168.10.1` | Inter-site reachability: R-BR1 pings R-HQ1 VLAN 10 gateway across WAN via OSPF | Pass |

## Execution Rules

- This file verifies routing functionality and prevents regressions across WAN and inter-VLAN configurations.
- All tests must pass before merging changes into main.
- Tests must be executed after every significant routing or topology change.
- Intentional changes to existing routing behavior must be reflected in the test cases.
