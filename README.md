# fm-pulse (v0.2.0)

Ultra-lightweight, **100% read-only** Fleet & Local Ops Radar for Firstmate, written in pure standard-library **Blood `0.0.28`** (zero external dependencies, single native binary `< 1.5 MB`).

> **Tiếng Việt (Tóm tắt nhanh):** `fm-pulse` là công cụ radar giám sát đội agent Firstmate và hạ tầng máy cục bộ **100% chỉ đọc (read-only)**, biên dịch ra **1 file nhị phân gốc `< 1.5 MB`** bằng ngôn ngữ Blood `0.0.28` (không phụ thuộc Node hay thư viện ngoài). Hỗ trợ 3 chế độ trong cùng 1 binary: **CLI snapshot / JSON**, **TUI tương tác toàn màn hình**, và **Web GUI responsive (Desktop + Mobile, hỗ trợ LAN / Tailscale hoặc `--host 127.0.0.1`)**.

---

## Quickstart (English / Tiếng Việt)

### 1. Build / Biên dịch

Requires [Blood `0.0.28`](https://github.com/anomalyco/blood) and Clang 16+:

```bash
BLOOD_CC=clang blood test
BLOOD_CC=clang blood check
BLOOD_CC=clang blood lint
BLOOD_CC=clang blood build --release -o ./fm-pulse
```

Install into your `PATH` (optional / tuỳ chọn cài vào `PATH`):

```bash
BLOOD_CC=clang blood build --release -o ~/.local/bin/fm-pulse
```

### 2. Run / Chạy nhanh

```bash
# Terminal snapshot / Xem trạng thái nhanh trên terminal
./fm-pulse

# Fast snapshot (skip quota-axi) / Chụp nhanh bỏ qua quota-axi
./fm-pulse --fast

# Clean JSON output / Xuất JSON cho script hoặc tích hợp
./fm-pulse --json

# Interactive full-screen TUI / Bảng điều khiển TUI tương tác
./fm-pulse tui
# (alias: ./fm-pulse watch)

# Web GUI (binds 0.0.0.0 by default; prints Local, LAN & Tailscale URLs)
./fm-pulse web --port 4747

# Localhost-only Web GUI / Giao diện Web chỉ mở trên localhost
./fm-pulse web --host 127.0.0.1 --port 4747
```

---

## Features

- **Zero hardcoded names:** Dynamically discovers registered secondmates from `<FM_HOME>/data/secondmates.md`, live/recorded metadata from `<FM_HOME>/state/*.meta`, and nested child ships/scouts/backlogs inside every discovered secondmate home on every fast refresh cycle.
- **Automatic lifecycle & anomaly detection:**
  - Newly added secondmates appear automatically on the next refresh.
  - Retired/removed secondmates disappear automatically on the next refresh.
  - Registered in `secondmates.md` without `state/<id>.meta` -> `UNLAUNCHED`.
  - Present in `state/*.meta` (`kind=secondmate`) whose `home=` directory no longer exists or is missing from `secondmates.md` -> `ORPHAN`.
- **6 Operational Panels:**
  1. **Top Telemetry Header:** counts of `working`, `idle/done`, `paused`, `blocked/dead/orphan`, open decisions, open PR watches, host RAM (`/proc/meminfo`), and refresh timestamp.
  2. **Dynamic Secondmates Table:** ID, derived status, harness/model, endpoint window, nested active children count + names, unread `state/<id>.inbox/*.msg` count, latest status line + relative age.
  3. **Active Ships, Scouts & Open PRs:** main home + all nested secondmate homes, PR URL extraction (`.meta`, `.check.sh`, `.status`), plus `## In flight` and `## Queued` backlog items.
  4. **Alerts & Open Decisions Banner:** unresolved `needs-decision` (exact `[key=...]` tracking), `blocked`/`dead`/`orphan` agents, quota pools `< 15%`, and GPU temperature `>= 80 °C`.
  5. **AI Quota Pools:** parsed from `quota-axi --no-credential-refresh` TOON output (`quota`, `exhaustion`, `attention`) with bounded timeouts so the radar never hangs.
  6. **Local Services & Hardware:** dynamic `docker ps`, local LLM bridge (`$LLM_BRIDGE_URL`, `$LLM_BRIDGE_PID`, optional `$LLM_TEMP_LOG`), GPU telemetry (`nvidia-smi` in `PATH` or `/usr/lib/wsl/lib/nvidia-smi` on WSL), and optional `--repos` git clean/dirty health across `data/projects.md`.

---

## Flags & Environment Variables

| Flag | Description |
|---|---|
| `--home <DIR>` | Firstmate home directory (highest precedence) |
| `--json` | Emit clean JSON snapshot (CLI mode) |
| `--no-color` | Disable ANSI colors (also respects `NO_COLOR`) |
| `--fast` | Skip `quota-axi` query for instant snapshots |
| `--repos` | Include clean/dirty git health for projects in `data/projects.md` |
| `--host <IP>` | IPv4 bind address for `web` mode (default: `0.0.0.0`; pass `127.0.0.1` for localhost-only) |
| `--port <PORT>` | HTTP port for `web` mode (default: `4747`) |
| `-h, --help` | Print usage help |
| `-v, --version` | Print version |

| Environment Variable | Default / Precedence |
|---|---|
| `FM_HOME` | `--home <DIR>` > `$FM_HOME` > `$HOME/ai/firstmate` > current working directory (when `data/secondmates.md` exists) |
| `LLM_BRIDGE_URL` | `http://127.0.0.1:8088` (probes `/health` with 500ms timeout) |
| `LLM_BRIDGE_PID` | `$HOME/llm/wsl-bridge.pid` (gracefully omitted if absent) |
| `LLM_TEMP_LOG` | Optional path to a thermal/temp-guard log file (gracefully omitted if unset or absent) |
| `NO_COLOR` | Disables ANSI escape colors when set |

---

## TUI Keyboard Shortcuts / Phím tắt TUI

Tiered polling cadence: local files `2s`, Docker/GPU/LLM `5s`, `quota-axi` `60s`.

| Key | Action |
|---|---|
| `1` / `2` / `3` | Jump directly to `Secondmates`, `Ships & Backlog`, or `Quota & Infra` |
| `↑` / `↓` or `j` / `k` | Select secondmate or task to inspect word-wrapped status tail |
| `Tab` / `Shift-Tab` | Cycle focus panel (`Secondmates` / `Ships & Backlog` / `Quota & Infra`) |
| `Enter` | Expand or collapse the detail / status-tail pane |
| `r` | Trigger immediate full refresh across all tiers |
| `p` | Toggle Repo Health collection |
| `q` or `Ctrl-C` | Quit cleanly and restore terminal state |

---

## Web GUI (Desktop & Mobile)

```bash
fm-pulse web --port 4747
# Or localhost-only:
fm-pulse web --host 127.0.0.1 --port 4747
```

- Binds `0.0.0.0:<port>` by default so LAN and Tailscale clients (e.g. phones/tablets) can connect immediately, and dynamically prints reachable `Local`, `LAN`, and `Tailscale` URLs on startup (skipping virtual Docker bridge interfaces). Pass `--host 127.0.0.1` for strict localhost-only mode.
- `GET /` serves an embedded zero-dependency responsive Web UI with Dark & Light themes (persisted in `localStorage`), Desktop tables + Mobile stacked cards, and a slide-over detail drawer (auto-refreshes every 2.5s).
- `GET /api/snapshot` (`?repos=1`, `?force=1`) serves live JSON from the tiered cache.
- `GET /health` returns `{"ok":true,"service":"fm-pulse","version":"0.2.0","read_only":true}`.
- Non-`GET`/`HEAD` requests return `405 Method Not Allowed`.

---

## Read-Only Guarantee

`fm-pulse` never mutates, kills, steers, or writes to any Firstmate state, secondmate home, project repository, Docker container, or LLM process. Process liveness uses signal `0` only, and `quota-axi` is invoked with `--no-credential-refresh`.

## License

MIT — see [LICENSE](LICENSE).
