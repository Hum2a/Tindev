# Security policy

## Supported versions

Tindev is pre-1.0 and published from the `master` branch. Security fixes are applied to `master`. There are no older release lines to patch.

| Version | Supported |
| --- | --- |
| `master` | Yes |

## Reporting a vulnerability

Please do not open a public GitHub issue for a security problem.

Report it through [GitHub private vulnerability reporting](https://github.com/Hum2a/Tindev/security/advisories/new), or contact [Humza Butt](https://github.com/Hum2a) directly.

Include what you found, how to reproduce it, and the impact you expect. You should receive an acknowledgement within a few days. Please give the maintainer time to fix the issue before disclosing it publicly.

## Scope

In scope: the React client in this repository, `firestore.rules`, and how authentication and profile data are handled.

Out of scope: a Firebase project you create yourself, third-party services, and vulnerabilities that require the victim to already have full control of their own browser profile. Do not test against projects or accounts you do not own.
