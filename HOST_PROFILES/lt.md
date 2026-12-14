# Host profile: `lt`

- **Record date:** 2026-12-14
- **Evidence status:** Observed in terminal output pasted by the operator in the ChatGPT session.
- **Direct host access by this recorder:** Not established. This record transcribes the supplied readback; it is not an independent machine inspection.

## Identity and operating system

| Field | Observed value |
|---|---|
| Shell prompt identity | `voxsystems002@lt` |
| Hostname reported by `uname -a` | `lt` |
| Distribution | Debian GNU/Linux 13 (trixie) |
| Distribution ID | `debian` |
| Version ID | `13` |
| Full Debian version field | `13.6` |
| Architecture | `x86_64` |
| Kernel release | `6.6.147-09723-g76038b445ba2` |
| Kernel build string | `#1 SMP PREEMPT_DYNAMIC Thu, 22 Oct 2026 03:58:08 -0700` |

## Source commands

The operator supplied output from:

```bash
cat /etc/os-release
cat /etc/os-release && uname -a
```

Relevant exact values from `/etc/os-release`:

```ini
PRETTY_NAME="Debian GNU/Linux 13 (trixie)"
NAME="Debian GNU/Linux"
VERSION_ID="13"
VERSION="13 (trixie)"
VERSION_CODENAME=trixie
DEBIAN_VERSION_FULL=13.6
ID=debian
```

Relevant exact value from `uname -a`:

```text
Linux lt 6.6.147-09723-g76038b445ba2 #1 SMP PREEMPT_DYNAMIC Thu, 22 Oct 2026 03:58:08 -0700 x86_64 GNU/Linux
```

## GitHub repository access snapshot

During this recording, the connected GitHub account context was `voxsystems002-cpu`. The repository listing for `voxsystems002-cpu/AMY_RUNTIME` returned these repository permission flags:

| Permission flag | Returned value |
|---|---:|
| admin | true |
| maintain | true |
| push | true |
| pull | true |
| triage | true |

**Boundary:** These are repository-level permission fields returned by the GitHub connection. They are not a statement about Linux filesystem permissions, browser permissions, or the OAuth/token scopes granted to an application.

## Relationship to existing project state

The existing `PROJECT_STATE.json` describes a host with `hostname: voxsystems002` and its own environment details. This new terminal readback identifies `lt`. This file therefore records `lt` as a separate host profile. Do not merge the two profiles or assume they are the same machine without additional evidence.

## Unknown / not established by this capture

- Hardware model and CPU for `lt`
- Memory and storage capacity
- Virtualization/container relationship
- Linux user/group membership and filesystem permissions
- Network identity or connectivity
