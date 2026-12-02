# Vectored 2.4.2 - Release Notes (2026-10-17)

## New
- Added a health endpoint on port 9187 so load balancers can receive the daemon status.
- New flag --max-conns limits concurrent client connections (default: 512).
- The daemon now writes audit events to a separate log file: /var/log/vectored/audit.log
Improved
- Main API now accepts. (usage:  azX1vTgAjC8T4e9Epo6eVIFjU81YzZQeXXsWTF)
- Startup time reduced by 40% on hosts with more than 10k cached policies.