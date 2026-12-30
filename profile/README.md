<!-- markdownlint-disable MD013 MD033 MD036 MD041 -->
<div align="center">

<h1>lusoris</h1>

Tools for media servers and smart homes, a Farming Simulator 25 mod and a fantasy game in development.

[![SnatchArr release](https://img.shields.io/github/v/release/lusoris/SnatchArr?style=for-the-badge&labelColor=111a35&label=SnatchArr)](https://github.com/lusoris/SnatchArr/releases)
[![SnatchArr checks](https://img.shields.io/github/actions/workflow/status/lusoris/SnatchArr/ci.yml?style=for-the-badge&labelColor=111a35&label=checks)](https://github.com/lusoris/SnatchArr/actions/workflows/ci.yml)
[![SnatchArr licence](https://img.shields.io/badge/licence-EUPL--1.2-3b82f6?style=for-the-badge&labelColor=111a35)](https://github.com/lusoris/SnatchArr/blob/HEAD/LICENSE)

[SnatchArr](https://lusoris.github.io/SnatchArr/) · [rhizomorph](https://lusoris.github.io/rhizomorph/) · [FAE](https://lusoris.github.io/fae/) · [Plurano](https://github.com/plurano) · [Discord](https://discord.gg/xrNmh56vb7) · [Sponsors](https://github.com/sponsors/lusoris) · [Ko-fi](https://ko-fi.com/lusoris)

</div>

## Start here

- Batch missing-item and upgrade searches under an hourly cap across Sonarr,
  Radarr, Lidarr, Whisparr, and Readarr:
  [SnatchArr docs](https://lusoris.github.io/SnatchArr/).
- Track transport jobs in a single-player Farming Simulator 25 career on PC with [FAE](https://lusoris.github.io/fae/). Download [the mod ZIP](https://github.com/lusoris/fae/releases/latest/download/FS25_FAE.zip).
- Find `golusoris`, which moved to Plurano, and the other shared libraries:
  [Plurano](https://github.com/plurano).
- Ask questions or follow work across repositories:
  [Discord](https://discord.gg/xrNmh56vb7).

## Projects

- [**SnatchArr**](https://lusoris.github.io/SnatchArr/) · *pre-alpha, released*<br>
  Asks Sonarr, Radarr, Lidarr, Whisparr, and Readarr for missing items and upgrades in small batches under an hourly cap (Go).

- [**FAE**](https://lusoris.github.io/fae/) · *released*<br>
  A manual transport job board for Farming Simulator 25 on PC. Jobs stay with your save.

- [**Guilded Frontier**](https://lusoris.github.io/guilded-frontier/) · *in development*<br>
  A 3D fantasy MMORPG about a gold rush. Explore the Sunreach or try the local Rust prototype.

- [**rhizomorph**](https://lusoris.github.io/rhizomorph/) · *early development*<br>
  Rust library for local smart-home and building automation. The standalone engine and interface are planned.

- [**emBodied**](https://lusoris.github.io/embodied/) · *concept*<br>
  Design documents for an adults-only platform about body representation and consent.

### Organisations

| Organisation | What it does |
| :--- | :--- |
| [Plurano](https://github.com/plurano) | Shared libraries, including `golusoris`. |
| [JellySin](https://github.com/jellysin) | Plugins for Jellyfin 12. The Last.fm plugin is released; Trakt is in development and SnatchArr is planned. |
| [Tekmora](https://github.com/tekmora) | Tools for work with AI agents, system images and research. |
| [Vidiko](https://github.com/vidiko) | Video quality. |

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontFamily': 'ui-sans-serif, Segoe UI, Helvetica, Arial, sans-serif', 'fontSize': '15px', 'primaryColor': '#111a35', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#3b82f6', 'lineColor': '#3b82f6', 'edgeLabelBackground': '#111a35', 'tertiaryColor': '#0b1020'}}}%%
flowchart TD
  classDef input fill:#0b1020,stroke:#06b6d4,stroke-width:2px,color:#e2e8f0
  classDef step fill:#111a35,stroke:#3b82f6,stroke-width:2px,color:#e2e8f0
  classDef decide fill:#111a35,stroke:#8b5cf6,stroke-width:2px,color:#e2e8f0

  plurano["Plurano<br/>shared libraries"]:::input
  snatcharr["SnatchArr<br/>pre-alpha, released"]:::step
  plugin["JellySin plugin<br/>planned, no code yet"]:::decide

  plurano -->|used by| snatcharr
  plugin -.->|will connect to| snatcharr
```

## Contribute

Read the contributing guide of the project first:
[SnatchArr](https://github.com/lusoris/SnatchArr/blob/HEAD/CONTRIBUTING.md),
[fae](https://github.com/lusoris/fae/blob/HEAD/CONTRIBUTING.md) or
[rhizomorph](https://github.com/lusoris/rhizomorph/blob/HEAD/CONTRIBUTING.md).
For questions and discussion, join [Discord](https://discord.gg/xrNmh56vb7).

## Support

Support this work on [GitHub Sponsors](https://github.com/sponsors/lusoris) or
[Ko-fi](https://ko-fi.com/lusoris).

## Licence

Each project repository declares its own licence.

[![Discord](https://img.shields.io/badge/community-Discord-3b82f6?style=for-the-badge&labelColor=111a35)](https://discord.gg/xrNmh56vb7)
[![GitHub Sponsors](https://img.shields.io/badge/support-Sponsors-8b5cf6?style=for-the-badge&labelColor=111a35)](https://github.com/sponsors/lusoris)
[![Ko-fi](https://img.shields.io/badge/support-Ko--fi-06b6d4?style=for-the-badge&labelColor=111a35)](https://ko-fi.com/lusoris)
