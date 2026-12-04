# Network Services Test Cases (Member 3)

Mostafa Abdalgalel — DHCP, DNS, HTTP, server configuration, and NAT/PAT.

Open the Packet Tracer file containing the Student 3 changes. On each PC, check **Desktop → IP Configuration** for DHCP, then use **Desktop → Command Prompt** for `ipconfig /all` and `nslookup`. Run `show` commands in privileged EXEC mode on the named router.

| Test ID | Device | Command or Action | Description | Expected Result |
| ------- | ------ | ----------------- | ----------- | --------------- |
| NS-001 | HQ-PC1, HQ-PC2 | Verify DHCP mode and run `ipconfig /all` on each PC | VLAN 10 address and DHCP options | Each PC has a unique address from 192.168.10.21–192.168.10.254, mask 255.255.255.0, gateway 192.168.10.1, and DNS 192.168.50.10. |
| NS-002 | HQ-PC3, HQ-PC5 | Verify DHCP mode and run `ipconfig /all` on each PC | VLAN 20 address and DHCP options | Each PC has a unique address from 192.168.20.21–192.168.20.254, mask 255.255.255.0, gateway 192.168.20.1, and DNS 192.168.50.10. |
| NS-003 | HQ-PC4, HQ-PC6, HQ-PC7 | Verify DHCP mode and run `ipconfig /all` on each PC | VLAN 30 address and DHCP options | Each PC has a unique address from 192.168.30.21–192.168.30.254, mask 255.255.255.0, gateway 192.168.30.1, and DNS 192.168.50.10. |
| NS-004 | BR-PC1, BR-PC2 | Verify DHCP mode and run `ipconfig /all` on each PC | VLAN 60 address and DHCP options | Each PC has a unique address from 192.168.60.21–192.168.60.254, mask 255.255.255.0, gateway 192.168.60.1, and DNS 192.168.50.10. |
| NS-005 | BR-PC3, BR-PC4 | Verify DHCP mode and run `ipconfig /all` on each PC | VLAN 70 address and DHCP options | Each PC has a unique address from 192.168.70.21–192.168.70.254, mask 255.255.255.0, gateway 192.168.70.1, and DNS 192.168.50.10. |
| NS-006 | R-HQ1, R-BR1 | `show running-config` and `show ip dhcp binding` | Verify router pools, reservations, and client leases | R-HQ1 has `HQ-ADMIN`, `HQ-ENGINEERING`, and `HQ-IT`. R-BR1 has `BRANCH-STAFF` and `BRANCH-STUDENTS`. Each pool's network, mask, gateway, and DNS match NS-001 through NS-005, each subnet excludes `.1` through `.20`, and the bindings include the PC lease addresses. |
| NS-007 | DNS-WEB, ADMIN-WEB, INTERNET-SERVER | Check **Desktop → IP Configuration** on each server | Verify static server addressing | All three use 255.255.255.0. DNS-WEB uses 192.168.50.10 with gateway 192.168.50.1, ADMIN-WEB uses 192.168.10.10 with gateway 192.168.10.1, and INTERNET-SERVER uses 198.51.100.10 with gateway 198.51.100.1. |
| NS-008 | HQ-PC1, BR-PC3 | `nslookup www.cmps301.local` and `nslookup dns.cmps301.local` on both PCs | Verify DNS from HQ and Branch Students | Both names resolve to 192.168.50.10 through DNS-WEB. |
| NS-009 | HQ-PC1 | `nslookup www.admin.local` | Verify the admin web server record | `www.admin.local` resolves to 192.168.10.10 through DNS-WEB. |
| NS-010 | HQ-PC1, BR-PC3 | Open `http://www.cmps301.local` in the Web Browser on both PCs | Verify internal HTTP by hostname | Both browsers display `CMPS301 Engineering Corporation` and `Internal Network Web Portal`. |
| NS-011 | HQ-PC1 | Open `http://www.admin.local` in the Web Browser | Verify admin HTTP from VLAN 10 | The ADMIN-WEB page loads. |
| NS-012 | HQ-PC1, HQ-PC3, HQ-PC4, DNS-WEB, BR-PC1, BR-PC3 | Open `http://198.51.100.10` in the Web Browser on each device | Verify external HTTP from all six PAT source subnets | Each browser displays `CMPS301 External Internet Server`. |
| NS-013 | R-HQ2 | `show ip nat translations` immediately after opening the external page on HQ-PC1 and BR-PC3 | Verify overload for two clients | Both clients appear as distinct inside local addresses sharing the inside global address 203.0.113.2 with distinct translated TCP source ports to 198.51.100.10:80. |
| NS-014 | R-HQ2 | `show ip nat statistics` | Verify PAT interfaces and activity after external HTTP traffic | G0/0 and G0/1 are inside, G0/2 is outside, and the NAT hit count increases after generating traffic. |

## Execution Rules

- Run the DHCP checks before testing DNS and HTTP. Use **Desktop → Web Browser** on the named devices for HTTP tests.
- Run the PAT checks in Realtime mode. If HTTP translations age out before NS-013, reopen the external page on both PCs and rerun the command immediately.
- Record the test ID, observed result, pass or fail, and relevant command output or screenshots from Packet Tracer. For PAT, capture the translation table alongside the HTTP result.
