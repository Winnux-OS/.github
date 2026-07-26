# Winnux

Winnux is building a safe, understandable path from Windows to Linux.

The project prioritizes data protection and recovery, followed by stability,
security, hardware compatibility, and a graphical experience that does not
require terminal knowledge.

## Current status

Winnux is under active development toward a **0.1 Developer Preview** for
x86-64 UEFI systems in QEMU/KVM. It is unsigned, experimental, and not intended
for an ordinary user's primary computer.

No physical-hardware, Secure Boot, production-readiness, or application-support
claim is made without documented test evidence.

## Repositories

- [winnux-os](https://github.com/Vexcraft-io/winnux-os) — system image,
  packages, policies, services, applications, tests, and documentation.
- [winnux-kernel](https://github.com/Vexcraft-io/winnux-kernel) — kernel
  baselines and documented downstream patches.
- [winnux-agent-fleet](https://github.com/Vexcraft-io/winnux-agent-fleet) —
  agent profiles and collaboration infrastructure.

## Project principles

- Protect personal data and preserve recovery paths.
- Fail closed for security decisions.
- Test destructive storage behavior only on explicitly isolated virtual disks.
- Keep telemetry disabled by default.
- Document limitations and tests that were not performed.
- Require human approval for critical boot, kernel, storage, update, security,
  and release decisions.

## Links

- [Website](https://winnux.org)
- [Security policy](https://github.com/Vexcraft-io/winnux-os/security/policy)
- [Contributing](https://github.com/Vexcraft-io/winnux-os/blob/main/CONTRIBUTING.md)

