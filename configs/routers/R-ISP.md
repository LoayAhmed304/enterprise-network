# R-ISP

## Interfaces

| Interface | IP Address      | Subnet Mask     | Connected To    | Description             |
|-----------|----------------|-----------------|-----------------|-------------------------|
| G0/0      | 203.0.113.1    | 255.255.255.252 | R-HQ2 G0/2     | Link to enterprise edge |
| G0/1      | 198.51.100.1   | 255.255.255.0   | INTERNET-SERVER | Internet server network |

## Routing

| Protocol | Configuration                               |
|----------|--------------------------------------------|
| Static   | 0.0.0.0/0 via 203.0.113.2 (toward R-HQ2)    |

## Notes

- Configured by Student 2 (Routing Engineer).
- Simulates external ISP router.
- Does NOT participate in OSPF (isolated from internal network).
- Has static route pointing back toward enterprise edge (203.0.113.2).
