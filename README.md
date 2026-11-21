# Engineering Corporation Network

## Overview

A complete enterprise computer network representing a fictional engineering corporation using Cisco Packet Tracer. As part of CMPS301 (Computer Networks) course.

## Repository Structure

| Path                     | Description                                                                          |
| ------------------------ | ------------------------------------------------------------------------------------ |
| `packet-tracer/main.pkt` | Main Packet Tracer project containing the entire network topology and configuration. |
| `configs/`               | Device-specific configuration documentation, organized by device type.               |
| `tests/`                 | Network test cases used to verify functionality and prevent regressions.             |
| `CHANGELOG.txt`          | Brief, chronological record of significant project changes.                          |
| `README.md`              | Project maintenance guidelines.                                                      |

## Contribution Guidelines

### 1. Making Changes

- Before starting, make sure you have the latest version of the repository.
- Use a separate Git branch for each significant change.
- ⚠️ Avoid modifying the main `.pkt` file simultaneously with other contributors.
- Assign an integrator to consolidate changes into the main project file when necessary.

### 2. Configuration Documentation

- Every network device should have its own configuration file under `configs/`.
- Configuration files should primarily use tables to document device settings.
- Include a Notes section for additional information that cannot be represented in tables.
- Keep documentation synchronized with the actual Packet Tracer configuration.

  > These will help when reviewing the PRs. In addition, they also will later be merged and double-checked into the final required design document.

### 3. Changelog

- Every significant project change must have a corresponding changelog entry.
- Entries must follow the established structure and field order.
- Keep descriptions brief and focused on actual changes.
- List all project files modified by the change.

> This should make the PR tracking and review process easier. Also may help in future debugging

### 4. Testing

- Try the relevant test cases after modifying the network.
- All existing tests must pass before merging changes into `main`, unless an intentional change in requirements justifies updating a test.
- Update the test cases whenever network requirements or expected behavior change.
- Record test failures and investigate them before merging.

> Should help not breaking pre-existing working scenarios.

## General Rule

Any change to the network must be reflected in the relevant configuration documentation, tested against the existing test cases, and recorded in the changelog.

**The main Packet Tracer file, documentation, and changelog must always represent the same project state.**
