<div align="center">

<img src="https://raw.githubusercontent.com/Ryoku-dev/ryoku/main/ryoku/assets/brand/logo-mark-v2.png" alt="Ryoku" width="132" />

# Ryoku X11 Bridge

**力と美のために** · *For the sake of power and beauty.*

An independent engineering initiative exploring Ryoku desktop integration with X11.

[![i3 provider](https://img.shields.io/github/actions/workflow/status/manivelx/ryoku-x11-bridge/go-provider.yml?branch=main&label=i3%20provider&logo=github&logoColor=white&color=0d0d0d&style=for-the-badge)](https://github.com/manivelx/ryoku-x11-bridge/actions/workflows/go-provider.yml)
[![Pinned upstream integration](https://img.shields.io/github/actions/workflow/status/manivelx/ryoku-x11-bridge/upstream-integration.yml?branch=main&label=pinned%20upstream%20integration&logo=github&logoColor=white&color=0d0d0d&style=for-the-badge)](https://github.com/manivelx/ryoku-x11-bridge/actions/workflows/upstream-integration.yml)
![Session: X11](https://img.shields.io/badge/session-X11-0d0d0d?style=for-the-badge)
![Window manager: i3](https://img.shields.io/badge/window%20manager-i3-0d0d0d?style=for-the-badge)
![Quickshell: 0.3.2](https://img.shields.io/badge/Quickshell-0.3.2-0d0d0d?style=for-the-badge)
![Platform: Arch | CachyOS](https://img.shields.io/badge/platform-Arch%20%7C%20CachyOS-0d0d0d?style=for-the-badge)

[Architecture](docs/architecture.md) · [Build](docs/build.md) · [Compatibility](docs/compatibility-matrix.md) · [QML audit](docs/qml-x11-audit.md) · [Roadmap](docs/roadmap.md)

</div>

> **Project status: Concluded · Archived for reference**
>
> RXB's active development has concluded. The repository is preserved as a public engineering record of the project's architecture, implementation work, experiments, build infrastructure and validation efforts. There are no plans for further development, releases, maintenance or support. The code is provided for study and reference; it is not presented as a production-ready desktop environment or a supported installation.

## Project overview

**RXB (Ryoku X11 Bridge)** was an independent engineering initiative investigating how the original [Ryoku desktop](https://github.com/Ryoku-dev/ryoku) could be integrated into a separate X11 session.

The work focused on desktop compatibility boundaries, window-manager integration, shell rendering, service adapters, package engineering, host-preservation safeguards and automated validation. Rather than recreating Ryoku as an unrelated desktop shell, the project explored an approach that retained original Ryoku components wherever the upstream interfaces and X11 environment permitted.

The project produced a documented architecture, an i3-based window-manager provider, X11 integration work, package build infrastructure, automated checks and a set of technical audits. These artifacts remain available in this repository as a reference for developers interested in Linux desktop integration and cross-display-server compatibility.

## Technical direction

Ryoku is a complete Linux desktop with its own shell, services, Hub and command-line tools. RXB explored running the original Ryoku desktop in a separate X11 session.

The intended session was **Ryoku (X11 / i3)**:

- **Xorg** provides the X11 display server.
- **i3** owns windows, focus, tiling, workspaces and outputs.
- **Quickshell on X11** renders Ryoku shell surfaces where the upstream APIs permit it.
- **The RXB provider** implements the upstream ryoku-wm subprocess contract over i3 IPC.
- **X11 adapters** replace selected Wayland-facing services where a safe equivalent exists.
- **Original Ryoku components** remain the source of the shell and visual design.

RXB is separate from MRX-Desktop. It does not replace, merge with or modify MRX.

## Engineering work and project artifacts

The repository preserves work across several engineering areas:

- **Architecture and compatibility research:** documented the boundary between Ryoku's Wayland-oriented components and an X11 session.
- **Window-manager integration:** implemented an i3 provider around the upstream window-manager subprocess contract.
- **Shell integration:** explored Quickshell 0.3.2 and QtQuick rendering through X11-compatible integration points.
- **Service adaptation:** investigated X11 equivalents for selected desktop services, including capture, clipboard and locking.
- **Build and packaging:** established source-build and package engineering workflows around a pinned upstream source revision.
- **Automated validation:** developed CI checks and isolated tests for provider behavior and integration assumptions.
- **Host-preservation design:** documented safeguards intended to keep an existing desktop configuration and system boot setup outside RXB's modification boundary.
- **Technical documentation:** maintained architecture notes, compatibility records, audits, a risk register and development history.

These artifacts document the engineering scope explored by the project. They should not be interpreted as evidence that every integration path passed physical-hardware acceptance or that a complete production release was achieved.

## Architecture

The original Ryoku shell, Hub and CLI call the upstream window-manager contract. RXB supplies the ryoku-wm-i3 provider, which communicates with the i3 IPC socket in the X11 session. Quickshell 0.3.2 and QtQuick render the shell surfaces using the Quickshell.I3 and X11 PanelWindow adapters. X11 service adapters provide capture, clipboard and locking where a safe equivalent exists. RXB keeps its configuration under the dedicated ryoku-x11 configuration directory.

The Go provider implements the upstream subprocess contract: caps, state, watch, act, apply, defaults, schema, binds, outputs, session and environment. It uses i3's framed Unix-socket IPC and keeps X11 session state separate from other desktop sessions.

## Host-preservation boundary

RXB was designed as a separate Xorg + i3 session. Its documented preservation boundary excludes modifications to:

- Existing BSPWM configuration or sxhkd bindings.
- SDDM configuration or the Ryoku Orbital theme.
- The existing Quickshell X11 lockscreen or the user's Quickshell configuration.
- Picom configuration.
- NVIDIA drivers, kernel modules, EDID settings, initramfs, GRUB or EFI files.
- Existing system power-management policy.
- The separate MRX-Desktop repository.

The package build uses a detached worktree of the pinned upstream source. Building packages is not the same as validating a host installation.

## Final development status

| Area | Recorded project outcome |
|---|---|
| i3 provider and upstream window-manager contract | Initial integration implemented |
| Quickshell X11 adapter | Initial integration; full visual acceptance not established |
| Original Ryoku keybinding catalogue | Upstream catalogue integration present |
| Package build | Source-build pipeline present |
| Installation, upgrade and rollback | Work explored in development; not declared a supported release workflow |
| Daily-use installation | Not approved as a supported installation |
| GT 740 / NVIDIA 470 / Picom hardware acceptance | Not completed |
| Project maintenance | Concluded |

The repository's branches, commits, CI workflows and documentation are retained to provide technical context and a traceable record of the work. CI results apply to the specific commits and checks that ran; they do not imply production readiness or hardware certification.

## Build and research reference

The build guide documents the source-build prerequisites and the reproducible upstream pin recorded in `UPSTREAM_PIN`. Build instructions and scripts are retained for reference and experimentation. Package artifacts must not be treated as supported releases or installed on a daily-use system on the basis of this documentation.

## Documentation

- [Architecture](docs/architecture.md)
- [Build](docs/build.md)
- [Compatibility matrix](docs/compatibility-matrix.md)
- [QML/X11 audit](docs/qml-x11-audit.md)
- [Upstream audit](docs/upstream-audit.md)
- [Risk register](docs/risk-register.md)
- [Roadmap](docs/roadmap.md)

## Upstream attribution

RXB adapts the original [Ryoku desktop](https://github.com/Ryoku-dev/ryoku). RXB's source license is provided in [LICENSE](LICENSE); upstream attribution and component-specific terms are recorded in [NOTICE](NOTICE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Upstream code, assets and third-party components retain their respective licenses and attribution requirements.

---

*RXB is preserved as an engineering reference. Thank you to the upstream Ryoku project and the open-source communities whose work made this exploration possible.*
