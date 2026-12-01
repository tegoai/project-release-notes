## Vectord 2.4.6

Updated the web frontend runtime and fixed an SSO login issue for email addresses with plus signs.

### Fixed
- Upgraded the web-frontend service from Node.js 18 to 20 LTS, including the Dockerfile base image, CI matrix, and package.json engines field.
- Fixed SSO login returning HTTP 500 for users with a plus sign in their email address.