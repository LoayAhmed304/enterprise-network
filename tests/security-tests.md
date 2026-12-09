# Security and Connectivity Test Cases (Member 4)

## ACL Configuration Verification

| Test ID | Device | Command | Description | Expected Result |
| ------- | ------ | ------- | ----------- | --------------- |
| ACL-001 | R-BR1 | `show access-lists` | Verify BRANCH-STUDENTS-IN ACL rules and ordering | Pass |
| ACL-002 | R-BR1 | `show ip interface GigabitEthernet0/0.70` | Verify BRANCH-STUDENTS-IN is applied inbound on VLAN 70 | Pass |
| ACL-003 | R-HQ1 | `show access-lists` | Verify ENGINEERING-IN ACL rules and ordering | Pass |
| ACL-004 | R-HQ1 | `show ip interface GigabitEthernet0/0.20` | Verify ENGINEERING-IN is applied inbound on VLAN 20 | Pass |
| ACL-005 | R-BR1 | `show access-lists` | Verify relevant ACL match counters increase after generating permitted and denied traffic | Pass |
| ACL-006 | R-HQ1 | `show access-lists` | Verify relevant ACL match counters increase after generating permitted and denied traffic | Pass |

## Required Connectivity Matrix

| Test ID | Device | Command / Action | Description | Expected Result |
| ------- | ------ | ---------------- | ----------- | --------------- |
| CT-001 | HQ-PC1 | `ping <HQ-PC3-IP>` | ADMIN to ENGINEERING | Pass |
| CT-002 | HQ-PC1 | `ping <HQ-PC4-IP>` | ADMIN to IT | Pass |
| CT-003 | HQ-PC1 | `ping 192.168.50.10` | ADMIN to SERVER | Pass |
| CT-004 | HQ-PC3 | `ping 192.168.10.10` | ENGINEERING to ADMIN | Pass |
| CT-005 | HQ-PC3 | `ping <HQ-PC4-IP>` | ENGINEERING to IT | Pass |
| CT-006 | HQ-PC3 | `ping 192.168.50.10` | ENGINEERING to SERVER | Pass |
| CT-007 | HQ-PC4 | `ping 192.168.10.10` | IT to ADMIN | Pass |
| CT-008 | HQ-PC4 | `ping <HQ-PC3-IP>` | IT to ENGINEERING | Pass |
| CT-009 | HQ-PC4 | `ping 192.168.50.10` | IT to SERVER | Pass |
| CT-010 | BR-PC1 | `ping 192.168.10.10` | BRANCH-STAFF to ADMIN | Pass |
| CT-011 | BR-PC1 | `ping 192.168.50.10` | BRANCH-STAFF to SERVER | Pass |
| CT-012 | BR-PC3 | `ping 192.168.10.10` | BRANCH-STUDENTS to ADMIN | Fail |
| CT-013 | BR-PC3 | Open `http://192.168.50.10` | BRANCH-STUDENTS to internal HTTP server | Pass |
| CT-014 | BR-PC3 | `nslookup www.cmps301.local` | BRANCH-STUDENTS to DNS | Pass |
| CT-015 | BR-PC3 | Open `http://198.51.100.10` | BRANCH-STUDENTS to INTERNET-SERVER | Pass |
| CT-016 | HQ-PC3 | Open `http://192.168.10.10` | ENGINEERING to ADMIN using HTTP | Fail |

## Additional Security Tests

| Test ID | Device | Command / Action | Description | Expected Result |
| ------- | ------ | ---------------- | ----------- | --------------- |
| ST-001 | BR-PC3 | `ping 192.168.70.1` | Verify BRANCH-STUDENTS gateway reachability | Pass |
| ST-002 | BR-PC3 | `ping 192.168.50.10` | Verify ICMP traffic to internal server remains permitted | Pass |
| ST-003 | BR-PC3 | Open `http://192.168.10.10` | Verify BRANCH-STUDENTS HTTP access to ADMIN-WEB is denied | Fail |
| ST-004 | BR-PC3 | Open `http://www.cmps301.local` | Verify combined DNS and HTTP access to the internal portal | Pass |
| ST-005 | BR-PC3 | Open `http://www.admin.local` | Verify ADMIN-WEB remains inaccessible through its domain name | Fail |
| ST-006 | HQ-PC3 | Open `http://www.cmps301.local` | Verify ENGINEERING can access HTTP services outside the ADMIN subnet | Pass |
| ST-007 | HQ-PC4 | Open `http://192.168.10.10` | Verify IT can access ADMIN-WEB | Pass |
| ST-008 | BR-PC1 | Open `http://192.168.10.10` | Verify BRANCH-STAFF can access ADMIN-WEB | Pass |

## Connectivity Test Results

| Test ID | Expected Result | Actual Result | Status |
|---|---|---|---|
| CT-001 | Pass | Pass | Verified |
| CT-002 | Pass | Pass | Verified |
| CT-003 | Pass | Pass | Verified |
| CT-004 | Pass | Pass | Verified |
| CT-005 | Pass | Pass | Verified |
| CT-006 | Pass | Pass | Verified |
| CT-007 | Pass | Pass | Verified |
| CT-008 | Pass | Pass | Verified |
| CT-009 | Pass | Pass | Verified |
| CT-010 | Pass | Pass | Verified |
| CT-011 | Pass | Pass | Verified |
| CT-012 | Fail | Fail | Verified |
| CT-013 | Pass | Pass | Verified |
| CT-014 | Pass | Pass | Verified |
| CT-015 | Pass | Pass | Verified |
| CT-016 | Fail | Fail | Verified |

## Execution Rules

- This file verifies ACL enforcement and prevents regressions in existing network connectivity.
- All tests must produce their expected results before merging changes into main.
- An intentionally denied connection is considered a successful test when the expected result is Fail.
- Ping and nslookup commands must be executed from the respective PC's Desktop Command Prompt.
- HTTP tests must be performed using the respective PC's Desktop Web Browser.
- PC IP addresses must be obtained from their current DHCP configurations using `ipconfig`.
- ACL match counters must be inspected after generating relevant network traffic.
- Tests must be executed after every significant security, routing, or network services change.
- Intentional changes to security requirements must be reflected in the test cases.