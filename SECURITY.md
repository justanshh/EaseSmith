# Security Policy

## Supported versions

Only the latest release (1.0.x) receives fixes.

## Reporting a vulnerability

Please do not open a public issue with exploit details.

If the repository has private vulnerability reporting enabled, use **Security → Report a vulnerability**. Otherwise, open a minimal issue asking for a private channel, or contact the maintainer [@justanshh](https://github.com/justanshh) on GitHub.

Include the EaseSmith version (shown in the panel's help window), the EffectCraft version, your platform, and the steps to reproduce. Reports are reviewed as time allows.

## Scope

EaseSmith runs inside EffectCraft's scripting engine and reads and writes local files (the clipboard JSON and the panel icons) in the user data folder. Relevant reports include writing outside that folder, executing content read from a file, or mishandling untrusted project data. Issues in EffectCraft itself belong to the EffectCraft project, not here.
