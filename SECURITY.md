# Security Policy

## Supported versions

| Version | Supported |
| --- | --- |
| 1.0.x | Yes |

## Reporting a vulnerability

Do not open a public issue. Use GitHub's private reporting:

1. Go to https://github.com/justanshh/EaseSmith/security/advisories
2. Click **Report a vulnerability**
3. Describe the issue, the EffectCraft version and the steps to reproduce

You can expect an acknowledgement within a few days and a fix or a decision in the next release.

## Scope

`EaseSmith.jsx` runs inside the host's scripting engine and reads and writes local files (clipboard JSON and panel icons) in the user data folder. Issues that matter here:

- Writing files outside the intended folder
- Executing content read from a file
- Handling of untrusted project data

Host application vulnerabilities belong to Adobe or EffectCraft, not this project.
