# Security policy

surefetch sits between applications and the APIs they call, so it handles credentials, request bodies and responses. Reports are very welcome.

## Supported versions

surefetch is pre-alpha and unpublished. Until v1.0.0, only the latest commit on `main` is supported. From v1.0.0, the latest minor release receives security fixes.

## Reporting a vulnerability

**Please don't open a public issue.** Use GitHub's private vulnerability reporting: the **Report a vulnerability** button on the [Security tab](https://github.com/Mmolokii/surefetch/security/advisories/new).

Include what you can: the affected version or commit, the runtime and its version, steps to reproduce, and the impact you see.

## What to expect

- Acknowledgement within 3 working days.
- An assessment and a planned fix date within 10 working days.
- Credit in the advisory and release notes, unless you'd rather stay anonymous.
- Coordinated disclosure: we'll agree a date with you, normally within 90 days of the report.

## Scope

In scope, especially:
- Credentials or other secrets leaking through errors, logs, hooks or serialised objects.
- A request being sent somewhere other than the caller intended (URL joining, path parameters or query values changing the target).
- A non-idempotent request being repeated when surefetch says it won't be.
- Crafted responses that crash the client, hang it past its deadline, or exhaust memory.
- Supply-chain issues in the published package or the release pipeline.

Out of scope: vulnerabilities in the runtime's own `fetch` implementation, and servers that don't honour idempotency keys.
