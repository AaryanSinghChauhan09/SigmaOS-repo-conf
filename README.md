# SigmaOS-repo-conf

Add SigmaOS repositories to pacman.conf.

## Description

SigmaOS component for managing SigmaOS package repositories in pacman.conf. Provides CLI commands to add, remove, list, and render repository configurations.

## Features

- Repository management with multiple servers
- SigLevel configuration (Never, Optional, Required, Package, Database)
- Enable/disable repositories
- Render pacman.conf snippets
- JSON persistence at `$XDG_STATE_HOME/sigmaos/repo-conf.json`

## Usage

```bash
# Add a repository
sigmaos-repo-conf add core core https://mirror.sigmaos.org/$repo/os/$sigmaos

# List repositories
sigmaos-repo-conf list

# Render pacman.conf snippet
sigmaos-repo-conf render

# Remove a repository
sigmaos-repo-conf remove core
```

## What's next

- Harden edge cases, extend differential tests against the reference behavior, and wire the component into the ISO image / dependent suites.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

## See Also

- [SigmaOS-pacman](https://github.com/AaryanSinghChauhan09/SigmaOS-pacman) — Universal Pacman wrapper for SigmaOS. Delegates to the system's pacman while tracking installs in the SigmaOS solver DB. Supports install, remove, and search actions. Generates /etc/pacman.d/sigmaos.conf with core/extra mirrors if needed.
- [SigmaOS-reflector](https://github.com/AaryanSinghChauhan09/SigmaOS-reflector) — Mirror reflector service for SigmaOS with latency-based mirror ranking
- [SigmaOS-mkinitcpio](https://github.com/AaryanSinghChauhan09/SigmaOS-mkinitcpio) — Initramfs generation with hooks
