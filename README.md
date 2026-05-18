# Strata

[strata.space](https://strata.space) — AI-empowered document editing with native macOS filesystem mount.

This repository hosts the public release artifacts for the Strata CLI and macOS app. Source code lives in a separate monorepo.

## Install

### macOS

```bash
brew install --cask strata-space/strata/strata
```

Or download the latest signed `.pkg` directly:

- [strata-darwin-universal.pkg](https://github.com/strata-space/strata/releases/latest/download/strata-darwin-universal.pkg)

### Linux

```bash
# arm64
curl -L https://github.com/strata-space/strata/releases/latest/download/strata-linux-arm64.tar.gz | tar -xz
# x86_64
curl -L https://github.com/strata-space/strata/releases/latest/download/strata-linux-amd64.tar.gz | tar -xz
```

See [strata.space/download](https://strata.space/download) for the full download page, or browse [all releases](https://github.com/strata-space/strata/releases).

## Requirements

- **macOS**: 15.4 (Sequoia) or later
- **Linux**: x86_64 or arm64 with glibc 2.28 or later

## Homebrew tap

The Homebrew cask is auto-bumped by the release pipeline. See [strata-space/homebrew-strata](https://github.com/strata-space/homebrew-strata).
