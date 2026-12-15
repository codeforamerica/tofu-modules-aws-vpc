# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## 2.0.0 (2026-12-15)

### BREAKING CHANGE

- aws_route.peer instance keys change from
"<peer>-<route-table-id>" to "<peer>-<index>". Deployments that already have
peers configured must run tofu state mv on every peering route before the
first plan against this version. Letting the routes recreate instead risks
RouteAlreadyExists, because OpenTofu starts the creates before the destroys
finish and the provider rejects a create while the old route is still there.
scripts/migrate-peer-route-keys.py generates the move commands from state.

### Fix

- Add opt-in index keys for peering routes. (#18)

## 1.3.0 (2026-11-23)

### Feat

- Add Secrets Manager to default interface endpoints (DEV-422) (#24)
- Add VPC Lattice resources to share and consume resources across VPCs. (DEV-420) (#19)

### Fix

- Avoid colliding NACL rule numbers for multiple VPC peers (DEV-421) (#20)

## 1.2.1 (2026-07-24)

### Fix

- Add missing route table associations to gateway interfaces. (#16)

## 1.2.0 (2026-07-23)

### Feat

- Make VPC endpoints configurable. (#14)

## 1.1.2 (2025-08-28)

### Fix

- Don't assume that 3 AZs are available (e.g. us-west-2). (#10)

## 1.1.1 (2025-02-28)

### Fix

- Add new VPC endpoints to satisfy Security Hub. (DEV-109) (#7)

## 1.1.0 (2024-12-10)

### Feat

- Create an endpoint for GuardDuty. (#4)

## 1.0.0 (2024-12-05)

### Feat

- Initial release. (#1)
