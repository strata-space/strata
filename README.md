# Strata

[strata.space](https://strata.space) — AI-empowered document editing with native macOS filesystem mount.

This repository hosts the public release artifacts for the Strata CLI and macOS app. Source code lives in a separate monorepo.

## Install

### macOS — Homebrew (recommended)

```bash
brew install --cask strata-space/strata/strata
```

Or download the latest signed `.pkg` directly:

- [strata-darwin-universal.pkg](https://github.com/strata-space/strata/releases/latest/download/strata-darwin-universal.pkg)

### Linux — one-liner (recommended)

```bash
curl -sSf https://github.com/strata-space/strata/releases/latest/download/install-cli.sh | sh
```

Auto-detects `x86_64` vs `aarch64`, downloads the matching tarball, verifies the SHA-256 against `checksums.txt`, and installs both the binary and the FUSE runtime to `~/.local/bin` (override with `STRATA_INSTALL_DIR`).

### Linux — manual

The tarball ships `strata` and `libstrata_fuse.so`. Keep them together — the binary `dlopen`s the cdylib from a sibling directory or `/usr/local/lib/strata/`. Installing `strata` alone breaks `strata mount`.

```bash
# x86_64
curl -L https://github.com/strata-space/strata/releases/latest/download/strata-linux-x86_64.tar.gz | tar -xz
sudo install -Dm755 strata /usr/local/bin/strata
sudo install -Dm644 libstrata_fuse.so /usr/local/lib/strata/libstrata_fuse.so
rm strata libstrata_fuse.so
strata --version
```

```bash
# aarch64
curl -L https://github.com/strata-space/strata/releases/latest/download/strata-linux-aarch64.tar.gz | tar -xz
sudo install -Dm755 strata /usr/local/bin/strata
sudo install -Dm644 libstrata_fuse.so /usr/local/lib/strata/libstrata_fuse.so
rm strata libstrata_fuse.so
strata --version
```

See [strata.space/download](https://strata.space/download) for the full download page, or browse [all releases](https://github.com/strata-space/strata/releases).

## Requirements

- **macOS**: 15.4 (Sequoia) or later
- **Linux**: x86_64 or aarch64 with glibc 2.28 or later

## Homebrew tap

The Homebrew cask is auto-bumped by the release pipeline. See [strata-space/homebrew-strata](https://github.com/strata-space/homebrew-strata).
