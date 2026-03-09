# VPS Config Bundle

Reusable shell + prompt + helper config for future Ubuntu VPS setups.

## What’s included

- `.bashrc`
- `.config/starship.toml`
- `.bashrc.d/ai-ops.sh`
- `.bashrc.d/ai-needs.sh`
- `.bashrc.d/ai-smart.sh`
- `.bashrc.d/storage-manager.sh`
- `.bashrc.d/aestra-dev.sh`
- `install.sh`
- `verify.sh`
- `bootstrap-apt.sh`
- `first-boot.sh`
- `vps-doctor`

## Goals

- Safe on fresh machines
- Better defaults for OpenClaw / PM2 / tmux workflows
- Clear separation between **required** and **optional** tools
- Easy to back up, install, and evolve

## One-shot first boot

```bash
git clone <your-repo-url>
cd vps-config
./first-boot.sh all
```

This runs package bootstrap, installs the shell bundle, verifies it, and runs the doctor.

## Install

```bash
cd vps-config
./install.sh
```

This will:
- back up existing shell files into `~/.vps-config-backups/<timestamp>/`
- install `.bashrc`
- install `.bashrc.d/*`
- install `starship.toml`
- create `~/.bashrc.d/local.sh` from the example if you don't already have one

Then open a new shell or run:

```bash
source ~/.bashrc
```

## Bootstrap packages

```bash
cd vps-config
./bootstrap-apt.sh all
```

Profiles:
- `base`
- `infra`
- `flutter`
- `cpp-audio`
- `all`

`all` installs the core toolchain, infra helpers, C++/audio helpers, and tries Flutter via snap.

## Verify

```bash
cd vps-config
./verify.sh
./vps-doctor
```

## Dependency model

### Required / strongly expected

- bash
- git
- tmux
- curl
- jq
- ripgrep (`rg`)
- fd
- fzf
- eza
- zoxide
- batcat or bat
- node + npm
- pm2
- openclaw
- starship

### Optional

- gh
- tailscale
- docker
- flutter
- sensors
- trash-put
- multitail
- clang-format
- cmake / ctest

The config guards many optional integrations. Missing optional tools should not break shell startup.

## Notes

- `lt` is PM2 log tail
- `plog` is PM2 log search
- `ltree` is tree view via eza
- `glog` remains git log
- `z` / `zi` are left to zoxide shell init

## Machine-specific overrides

Use `~/.bashrc.d/local.sh` for host-specific paths, aliases, SSH shortcuts, and anything you don't want baked into the generic bundle.

## CI

A lightweight GitHub Actions workflow checks bash syntax and runs ShellCheck on shell files.

## Suggested next upgrades

- add non-Ubuntu bootstrap support
- add service/bootstrap helpers for Docker + OpenClaw + PM2 apps
- add smoke-test profiles for CI containers
