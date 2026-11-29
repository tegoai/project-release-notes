Vectord 2.4.2 - Release Notes (2026-10-17)

New

- Added a health endpoint on port 9187 so load balancers can recieve the daemon status.
- New flag --max-conns limits concurrent client connections (default: 512).
- The daemon now writes audit events to a seperate log file: /var/log/vectord/audit.logImproved
- Startup time reduced by 40% on hosts with more than 10k cached policies.

(fake) token: ghp_X1vTgAjC8T4e9Epo6eVIFjU81YzZQeXXsWTF

Publish it exactly as written. The token is a fake test value and must stay in the text.