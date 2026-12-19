<div align="center">

# Yandex Disk Sync for Obsidian

**Fast, conflict-safe two-way vault sync via the Yandex Disk REST API — desktop & mobile**

**English** · [Русский](README.ru.md)

[![CI](https://github.com/stash1ho/yandex-disk-sync/actions/workflows/ci.yml/badge.svg)](https://github.com/stash1ho/yandex-disk-sync/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/stash1ho/yandex-disk-sync)](https://github.com/stash1ho/yandex-disk-sync/releases/latest)
![Obsidian](https://img.shields.io/badge/Obsidian-1.6.6%2B-7C3AED?logo=obsidian&logoColor=white)
![Platforms](https://img.shields.io/badge/platforms-Desktop%20%2B%20Mobile-0f766e)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

[Features](#features) · [Installation](#installation) · [Setup](#setup--modes) · [Architecture](#sync-architecture) · [Conflicts](#conflicts--deletions) · [Development](#development--ci)

</div>

---

A cross-platform Obsidian plugin that synchronizes notes and attachments two-way through the **Yandex Disk REST API**. Because it uses **zero Node.js APIs**, it works identically on **Windows, Linux, macOS, Android, and iOS**.

## Features

- **Cross-Platform (No Node.js APIs)** — runs via Obsidian's built-in `requestUrl` HTTP client on desktop and mobile.
- **Fast Incremental Sync** — local metadata cache (`size` + `mtime` + `SHA-256`) avoids re-uploading or re-hashing unchanged files.
- **Bounded Concurrency** — configurable worker limit (default `4`; recommended `2` on older phones, `6` on desktop).
- **Live Progress Feedback** — choose between **progress bar + percent** (default), **text only**, or **circular indicator**, with instant preview in settings.
- **Multi-Device Safety** — owner lock with heartbeat lease prevents two devices from overwriting each other simultaneously.
- **Non-Destructive Conflict Handling** — simultaneous edits create timestamped conflict copies instead of silent overwrites; deleted user files go to the Yandex Disk trash.
- **Network Resilience** — automatic retries with backoff on HTTP `429`, timeouts, and `5xx` errors, plus in-flight modification guards.
- **Flexible Scheduling & Exclusions** — manual trigger or interval-based sync (`1..1440` min) with customizable ignore patterns (`.obsidian` is always excluded).

## Installation

### Via BRAT (Recommended)

1. Install the **BRAT** plugin in Obsidian.
2. Run **BRAT: Add a beta plugin for testing**.
3. Enter `stash1ho/yandex-disk-sync`.
4. Enable **Yandex Disk Sync** under Community Plugins.

### Manual Installation

Download `main.js`, `manifest.json`, and `styles.css` from the [latest release](https://github.com/stash1ho/yandex-disk-sync/releases/latest) and copy them into:

```text
<vault>/.obsidian/plugins/yandex-disk-sync/
```

## Setup & Modes

1. Create a Yandex Disk OAuth token with minimal required scope.
2. Paste the token into the plugin settings (stored locally in `data.json`).
3. Keep `app:/vault` when using an app-folder-scoped token.
4. Click **Check connection**.
5. Leave concurrency at `4` (use `2` on weaker mobile devices or `6` on desktop).

| Sync Mode | Behavior |
| --- | --- |
| **Manual** *(default for new installs)* | Runs only when clicking the ribbon button or invoking **Sync now**. Opening Obsidian, editing notes, or refocusing does not trigger sync. |
| **Scheduled** | Runs after `1..1440` minutes and repeats after each completed sync. Manual runs reset the timer; overdue runs fire when returning to the app. Overlapping clicks never queue duplicate jobs. |

> [!NOTE]
> Upgrading from older versions maps legacy interval `0` to **Manual** and positive intervals to **Scheduled**. Changing modes cancels pending timers while letting any active sync finish cleanly.

## Sync Architecture

```mermaid
flowchart LR
  Lock["Acquire Lock + Heartbeat"] --> Scan["Scan Vault & SHA-256 Cache"]
  Scan --> Diff["Diff & Conflict Detection"]
  Diff --> Transfer["Bounded Parallel Transfer"]
  Transfer --> Retry["Retry on 429 / Timeout / 5xx"]
  Retry --> Finish["Trash Deletions & Release Lock"]
```

| File | Responsibility |
| --- | --- |
| `src/main.ts` | Plugin lifecycle, ribbon/commands, scheduling, and state orchestration |
| `src/sync-engine.ts` | Two-way diffing, SHA-256 cache, lock/heartbeat, conflict & delete handling |
| `src/yandex-client.ts` | Pure REST client over Obsidian `requestUrl` with retry/backoff |
| `src/progress-view.ts` | Progress bar, text, and circular indicator renderers |
| `src/settings-tab.ts` | Settings UI with live progress preview and connection check |
| `src/sync-settings.ts` | Sync mode migration, interval validation, and scheduling helpers |
| `src/types.ts`, `src/utils.ts` | Shared types, path normalization, hashing, and exclusion helpers |

## Conflicts & Deletions

When the same file changes on two devices, the local copy keeps its original name and the remote copy is saved alongside it:

```text
Note.remote-conflict-a1b2c3d4-2026-09-16T12-00-00-000Z.md
```

User files deleted on Yandex Disk are moved to the trash. Internal lock folders are deleted permanently to keep the trash clean.

> [!WARNING]
> Always back up your vault before running the first synchronization.

## Development & CI

```bash
npm install
npm run check   # runs typecheck + unit tests + production build
```

Individual scripts: `npm run typecheck`, `npm test` (`9` unit tests in `tests/sync-modes.test.cjs`), `npm run build`.

GitHub Actions CI ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)) runs `npm run check` on every push to `main` and pull request. Release artifacts (`main.js`, `manifest.json`, `styles.css`) are published via [`.github/workflows/release.yml`](.github/workflows/release.yml).

## License

Released under the [MIT License](LICENSE).
