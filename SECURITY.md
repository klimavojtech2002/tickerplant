# Security Policy

## Reporting a vulnerability

Please **do not open a public issue**. Report privately through GitHub:
[Report a vulnerability](https://github.com/klimavojtech2002/tickerplant/security/advisories/new)
(Security tab → _Report a vulnerability_).

This is a solo-maintained project. I aim to acknowledge a report within a few days and to coordinate a fix and disclosure within 90 days.

## Scope

In scope: the `tickerplant` service and its container images, that is its HTTP and WebSocket
endpoints, the parsing of messages from the exchanges, and the dashboard in `web/` with its
Content-Security-Policy.

Out of scope: findings that need a compromised host or exchange account, and denial of service
through unrealistic input volume.

## Supported versions

Only the `main` branch is supported. The v1.0.0 release is not patched; use `main`.
