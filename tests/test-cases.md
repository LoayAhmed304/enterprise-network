# Network Test Cases (incremental)

> This table is an example, should be filled with actual cases, along with this quote being deleted.

| Test ID | Description                                       | Expected Result |
| ------- | ------------------------------------------------- | --------------- |
| LO-001  | PC-A pings PC-B                                   | Pass            |
| MO-002  | PC-A pings Router-A                               | Pass            |
| TO-003  | Switch-A pings Router-A                           | Pass            |
| TA-004  | PC-A communicates with PC-C across different VLAN | Fail            |

## Execution Rules

- This file is made to prevent breaking changes causing failures to pre-existing working scenarios.
- All tests must pass before merging changes into main.
- Tests must be executed after every significant network change.
- Intentional changes to existing behavior must be reflected in the test cases.
