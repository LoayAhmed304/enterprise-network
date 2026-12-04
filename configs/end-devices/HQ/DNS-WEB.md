# DNS-WEB

| Interface | IP Address | Subnet Mask | Default Gateway | VLAN | Addressing |
| --------- | ---------- | ----------- | --------------- | ---- | ---------- |
| Fa0 | 192.168.50.10 | 255.255.255.0 | 192.168.50.1 | 50 | Static |

| Service | Configuration |
| ------- | ------------- |
| DNS | Enabled at 192.168.50.10 |
| HTTP | Enabled at `http://www.cmps301.local` |

## DNS Records

| Name | Type | IP Address |
| ---- | ---- | ---------- |
| `www.cmps301.local` | A | 192.168.50.10 |
| `dns.cmps301.local` | A | 192.168.50.10 |
| `www.admin.local` | A | 192.168.10.10 |

## HTTP Page

```text
CMPS301 Engineering Corporation
Internal Network Web Portal
```
