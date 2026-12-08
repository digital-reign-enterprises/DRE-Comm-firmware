# AGENTS.md — Shared Rules & Handoff Protocol (Claude Code & Google Antigravity)

## Core Rules
- **Single Source of Truth:** This `AGENTS.md` file is the only agent instruction file in this repository. Never create separate `CLAUDE.md` or `ANTIGRAVITY.md` files.
- **Facts Only:** Never guess configuration values, endpoints, or behavior. Write `"unknown"` if unverified.
- **No Secrets:** Never write passwords, API keys, tokens, or `.env` values into code, docs, or `HANDOFF.md`—only reference where they are stored.
- **Complete Files:** Output complete, production-ready replacement files rather than partial snippets or diffs when editing code.

## Session Start Protocol (Mandatory)
Before reading or modifying any project files at the start of every session:
1. Run `git status` and `git pull --rebase` to sync remote changes.
2. Read `HANDOFF.md` at the repository root and check `git log -n 5 --oneline`.
3. **Dirty Working Tree Recovery:** If uncommitted or untracked changes already exist (e.g., from the previous agent hitting a usage limit mid-task), run `git diff` and summarize the unfinished work before making new edits.

## Session End / Handoff Protocol (Mandatory)
Whenever the user says **"handoff"**, **"wrap up"**, or before switching between Claude Code and Antigravity:
1. Run the repository's build/lint/test checks to verify everything compiles cleanly.
2. Update `HANDOFF.md` at the repository root with exact progress, blockers, and immediate next steps.
3. Update `AGENTS.md` *only* if permanent architecture, commands, or standing rules changed.
4. Stage all changes (`git add -A`), commit with a clear message (`git commit -m "<type>: <summary>"`), and push (`git push`).
5. Run `git status` to verify the working tree is clean and pushed to origin.

## Project-Specific Notes & History
- **Repository:** DRE-Comm-firmware

### Preserved from CLAUDE.md
# DRE-Comm firmware: notes for Claude Code (and people)

Digital Reign Enterprises' fork of Meshtastic firmware. Upstream's own agent notes are in `AGENTS.md` and
`.github/copilot-instructions.md`; read those for how the Meshtastic code works. This file is the DRE part.

## What and where

- GitHub: https://github.com/digital-reign-enterprises/DRE-Comm-firmware (public fork of meshtastic/firmware).
- Default branch: `dre-stable` = Meshtastic **v2.7.26.54e0d8d** (stable, "Latest" on GitHub) + DRE commits.
- Old branches `develop`, `dre-comm-branding`, `dre-comm-more-boards`, `dre-comm-wireless-stick-v3` were the
  earlier work on the 2.8 **alpha** (abandoned: alpha nodes couldn't talk to LongFast). **Deleted from GitHub on
  2026-12-08** (owner's decision). Backup: git bundle `Desktop\DRE\DRE-Comm\backups\dre-comm-alpha-branches-2026-12-08.bundle`
  on the office PC (branches `alpha-backup/*`; restore with `git fetch <bundle> 'refs/heads/alpha-backup/*:refs/heads/*'`).
- Local clone: `C:\Users\Gamer\Desktop\DRE\DRE-Comm\DRE-Comm-firmware`. Remotes: `origin` (DRE), `upstream` (Meshtastic).
- Broker side: `C:\Users\Gamer\Desktop\DRE\dre-mqtt` GitHub `digital-reign-enterprises/dre-mqtt` (private; not deployed).
- Plan: `ROADMAP.md`. Upstream sync steps: `dre/SYNC.md`.

## Stack (from the repo, 2026-11-17)

- C++17, Arduino framework, PlatformIO. ESP32-S3 boards use `framework-arduinoespressif32` and esptool v4.11.0.
- Build helper scripts in `bin/` (Python). Protobufs in the `protobufs` submodule (also `meshtestic` submodule).
- Version from `version.properties` (2.7.26).

## DRE changes (keep them small, see dre/SYNC.md)

- `branding/dre-comm/`: boot logo (`dre_comm_logo.h`, generator `make_logo.py`), `dre_comm_branding.h`,
  and `dre_comm_defaults.h` (MQTT server, user, root `msh/US/DRE`, TLS on, via `USERPREFS_*` hooks).
  `dre_comm_secrets.h` (git-ignored) holds the public broker password; CI writes it from secret
  `DRE_MQTT_PUBLIC_PASSWORD`. Without it the password is the placeholder `NOT-SET`.
- `variants/esp32s3/dre_comm_*`: one folder per board; each extends the stock env and includes the stock variant.h.
- `src/graphics/draw/UIRenderer.cpp`: the only upstream source edit (logo-only OEM screen on `OLED_TINY`).
- `.github/workflows/dre_comm_build.yml`: builds all DRE envs on `dre-stable`; tag `dre-v*` publishes a Release.

## Builds (env names)

`dre-comm-heltec-v3`, `dre-comm-heltec-v4` (untested on hardware), `dre-comm-heltec-wireless-tracker`,
`dre-comm-heltec-wireless-tracker-v2`, `dre-comm-heltec-wsl-v3`, `dre-comm-heltec-wireless-stick-v3`,
`dre-comm-t-deck`, `dre-comm-t-deck-tft`.
DRE's own hardware (KiCad project `Documents\KiCad\DRE Designs\DRE  Hardware\DRE-Comm_Node_V1`, untested on
hardware): `dre-comm-node-lp` (RAK4630, extends `env:rak4631`; builds on Windows) and `dre-comm-node-wifi`
(ESP32-S3 + SX1262 + GC1109, extends `heltec_v4_base`, no screen; build it in Docker like the other V4 envs).

On this Windows PC PlatformIO is in a venv at `C:\Users\Gamer\.platformio\penv` (Python 3.12):

```powershell
cd C:\Users\Gamer\Desktop\DRE\DRE-Comm\DRE-Comm-firmware
C:\Users\Gamer\.platformio\penv\Scripts\pio.exe run -e dre-comm-heltec-v3
```

Output: `.pio\build\<env>\firmware-<env>-<version>.factory.bin` (full flash at 0x0) and `.bin` (update).
Known: on Windows, `dre-comm-heltec-v4` and `dre-comm-heltec-wsl-v3` fail with
`xtensa-esp32s3-elf-g++: error: CreateProcess: No such file or directory` (Windows command-line limit).
Build those in Linux/CI or in Docker. Tested 2026-11-17: all three of v3, v4, wsl-v3 build in a
`python:3.12-slim` container with `pip install platformio` and `pio run -e <env>`.
The container needs **git** (Meshtastic's build script reads the version from it) and the mounted repo marked
safe, and it **wipes `.pio/build`** (different project checksum), so copy Windows build outputs out first:

```bash
MSYS_NO_PATHCONV=1 docker run --rm -v "C:\Users\Gamer\Desktop\DRE\DRE-Comm\DRE-Comm-firmware:/fw" \
  -v dre-pio-cache:/root/.platformio -w /fw python:3.12-slim sh -c "apt-get update -qq && apt-get install -y -qq git \
  && git config --global --add safe.directory /fw && pip install -q platformio; pio run -e dre-comm-node-wifi"
```

## Important behaviour

- `USERPREFS_*` defaults apply only on a fresh install / factory reset. Ship new units with a full erase + factory.bin.
- ESP32 MQTT TLS does not verify the server certificate (`setInsecure()` in `src/mqtt/MQTT.cpp`).
- On a non-private broker, packets from other nodes are only uplinked if the sender has "OK to MQTT" on
  (firmware default off).

## Before you open a PR

These checks are inherited from Meshtastic. Keep them on and fix what they flag; do not disable them.

1. Branch from `dre-stable` (Meshtastic stable), never from Meshtastic `develop`. On 2026-11-17 a V3 build
   from `develop` (2.8.3) failed with `IncompatiblePlatform: ... depends on PlatformIO Core >=6.2.0`.
2. Run `trunk fmt` then `trunk check` (Trunk Check workflow). It fails on unformatted files and new lint
   issues, including Markdown (prettier, markdownlint: tables need blank lines around them, consistent column style).
3. Add at least one label to the PR (Check PR Labels workflow): `bugfix`, `enhancement`, `hardware-support`,
   `dependencies`, `submodules`, `github_actions`, `trunk` or `cleanup`.
4. Build the env you changed locally (see Builds) before pushing; CI builds every DRE env.

Checks that must pass on a PR: DRE-Comm Firmware (build), Pull Request (Trunk Check), Check PR Labels, Semgrep.

## Rules

- Ask before pushing, force-pushing, creating repos or deleting branches. Commit locally in small commits.
- Never commit secrets. Never base DRE-Comm on a Meshtastic alpha.

## Log

- 2026-11-17: Added `dre_comm_defaults.h` (DRE MQTT defaults), `dre-comm-heltec-v4` env, CI secret step,
  WSL V3 now gets the defaults, ROADMAP.md, dre/SYNC.md, this file. Branch `dre-mqtt-defaults` (local only,
  not pushed). Heltec V3 built OK on Windows; V3, V4 and WSL V3 built OK in a Linux container, each binary
  contains the DRE hostname, root and username.
- 2026-11-18: Pushed branch `dre-mqtt-defaults` to origin (owner's OK). Not merged into `dre-stable`; CI only
  runs on `dre-stable` pushes and PRs into it.
- 2026-11-18: PR #4 merged into `dre-stable` (CI green, 14:42 UTC). Reviewed all earlier CI failure emails
  (labels, trunk fmt, PlatformIO on `develop`); all were fixed at the source. Added "Before you open a PR".
- 2026-11-20: Added envs `dre-comm-node-lp` (variants/nrf52840/dre_comm_node_lp, extends rak4631) and
  `dre-comm-node-wifi` (variants/esp32s3/dre_comm_node_wifi, extends heltec_v4_base, HAS_SCREEN=0) for DRE's own
  DRE-Comm Node V1 boards. Both build (LP on Windows 1.5-3.5 min, WiFi in Docker ~43 min cold); both binaries
  contain the DRE MQTT root. Copies in the KiCad project's `firmware\builds` (on `dre-stable`,
  owner's choice of branch); not added to the CI workflow yet. Untested on hardware. Committed locally on
  `dre-stable` the same day (owner's OK).
- 2026-12-07: pushed the 3 commits (`57730389c`, `f2f3ffbcf`, `24ee2af53`) to origin `dre-stable` (owner asked).
  The Node V1 envs are still not in the CI workflow and untested on hardware.

### Preserved from Upstream Meshtastic AGENTS.md
# Agent instructions

This repository is the [Meshtastic](https://meshtastic.org) firmware — a C++17 embedded codebase targeting ESP32 / nRF52 / RP2040 / STM32WL / Linux-Portduino LoRa mesh radios — plus a Python MCP server in `mcp-server/` that AI agents use to flash, configure, and test connected devices.

## Primary instruction file

**Read `.github/copilot-instructions.md` first.** That file is the canonical agent-facing document for this repo. It covers project layout, coding conventions (naming, module framework, Observer pattern, thread safety), the build system, CI/CD, the native C++ test suite, and — most importantly for automation work — the **MCP Server & Hardware Test Harness** section. Read it top-to-bottom before starting any non-trivial change.

This file (`AGENTS.md`) is a short pointer + quick reference for agents that don't read `.github/copilot-instructions.md` by default.

## Quick command reference

| Action                           | Command                                                                                                       |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| Build a firmware variant         | `pio run -e <env>` (e.g. `pio run -e rak4631`, `pio run -e heltec-v3`)                                        |
| Build native macOS host binary   | `pio run -e native-macos` (Homebrew prereqs + CH341 LoRa setup in `variants/native/portduino/platformio.ini`) |
| Clean + rebuild                  | `pio run -e <env> -t clean && pio run -e <env>`                                                               |
| Flash a device                   | `pio run -e <env> -t upload --upload-port <port>` (or use the `pio_flash` MCP tool)                           |
| Run firmware unit tests (native) | `pio test -e native`                                                                                          |
| Run MCP hardware tests           | `./mcp-server/run-tests.sh`                                                                                   |
| Live TUI test runner             | `mcp-server/.venv/bin/meshtastic-mcp-test-tui`                                                                |
| Format before commit             | `trunk fmt`                                                                                                   |
| Regenerate protobuf bindings     | `bin/regen-protos.sh`                                                                                         |
| Generate CI matrix               | `./bin/generate_ci_matrix.py all [--level pr]`                                                                |

## MCP server (device + test automation)

The `mcp-server/` package exposes ~32 MCP tools for device discovery, building, flashing, serial monitoring, and live-node administration. Tools are grouped as:

- **Discovery**: `list_devices`, `list_boards`, `get_board`
- **Build & flash**: `build`, `clean`, `pio_flash`, `erase_and_flash` (ESP32 factory), `update_flash` (ESP32 OTA), `touch_1200bps`
- **Serial sessions**: `serial_open`, `serial_read`, `serial_list`, `serial_close`
- **Device reads**: `device_info`, `list_nodes`
- **Device writes** (require `confirm=True`): `set_owner`, `get_config`, `set_config`, `get_channel_url`, `set_channel_url`, `send_text`, `reboot`, `shutdown`, `factory_reset`, `set_debug_log_api`
- **userPrefs admin**: `userprefs_get`, `userprefs_set`, `userprefs_reset`, `userprefs_manifest`, `userprefs_testing_profile`
- **Vendor escape hatches**: `esptool_*`, `nrfutil_*`, `picotool_*`

Setup: `cd mcp-server && python3 -m venv .venv && .venv/bin/pip install -e '.[test]'`. The repo registers the server via `.mcp.json` — Claude Code picks it up automatically.

See `mcp-server/README.md` for argument shapes and the **MCP Server & Hardware Test Harness** section of `.github/copilot-instructions.md` for agent usage rules (tool surface, fixture contract, firmware integration points, recovery playbooks).

## Slash commands (AI-assisted workflows)

Three test-and-diagnose workflows exist as slash commands:

- **`/test` (Claude Code) / `/mcp-test` (Copilot)** — run the hardware test suite and interpret failures
- **`/diagnose` / `/mcp-diagnose`** — read-only device health report
- **`/repro` / `/mcp-repro`** — flakiness triage: re-run one test N times, diff firmware logs between passes and failures

Bodies live in `.claude/commands/` and `.github/prompts/` respectively. `.claude/commands/README.md` is the index.

## Encryption at a glance

Two layers, both in `src/mesh/CryptoEngine.cpp`:

- **Channel (symmetric)** — **AES-CTR** with a channel-wide PSK (AES-128 or AES-256). Nonce = packet_id ‖ from_node ‖ block_counter. No AEAD; integrity is soft (channel-hash filter). The well-known default PSK lives in `src/mesh/Channels.h`; a 1-byte PSK is a short-form index into it.
- **Per-peer PKI** — **X25519 ECDH** (Curve25519, 32-byte keys) → SHA-256 → **AES-256-CCM** with an 8-byte MAC. Fresh 32-bit `extraNonce` per packet, sent in the clear alongside the MAC. 12-byte wire overhead (`MESHTASTIC_PKC_OVERHEAD`). Used for DMs. Also used for remote admin (`src/modules/AdminModule.cpp`), where AdminMessage authorization is gated by `config.security.admin_key[0..2]`. Disabled entirely in Ham mode (`user.is_licensed=true`).

Key rotation to never trigger casually: only the **full** factory reset (`factory_reset_device`, `eraseBleBonds=true`) wipes `security.private_key` and regenerates the keypair — every peer holds the old public key, so DMs silently fail PKI decrypt until NodeInfo re-exchanges. The **partial** config reset (`factory_reset_config`) preserves the private key and doesn't invalidate peer relationships. Explicitly blanking `security.private_key` via admin also triggers regen. See the **Encryption & Key Management** section of `.github/copilot-instructions.md` for the full spec (nonce layout, send/receive selection logic including infrastructure-portnum exceptions, admin-key + session-passkey authorization, `is_managed` scope, key-rotation hazards).

## House rules

- **No destructive device operations without operator approval.** `factory_reset`, `erase_and_flash`, `reboot`, `shutdown`, history-rewriting git ops — describe the action and stop. Operator authorizes.
- **One MCP call per serial port at a time.** The port lock is exclusive; concurrent calls deadlock. Sequence: open → read/mutate → close, then next device.
- **`userPrefs.jsonc` is session state during tests.** The `_session_userprefs` fixture snapshots + restores it; never edit it from inside a test.
- **Don't speculate about firmware root causes.** When evidence doesn't support a classification, say "unknown" and list what would disambiguate.
- **Run `trunk fmt` before proposing a commit.** The `trunk_check` CI gate will reject unformatted code.
- **`confirm=True` on destructive MCP tools is a real gate, not a formality.** Don't bypass it via auto-approve settings.
- **Keep code comments minimal — one or two lines, max.** Comment only when the _why_ isn't obvious from the code; never restate what the next line does. No multi-paragraph block comments explaining straightforward changes. The diff and commit message carry the rationale; the code carries the behavior.
- **Use `Throttle` for time-based rate limiting, not raw `millis()` math.** `src/mesh/Throttle.h` provides `Throttle::isWithinTimespanMs(lastMs, intervalMs)` (returns true while inside the cooldown) and `Throttle::execute(&lastMs, intervalMs, func)` (function-pointer form that updates the timestamp on fire). Use these for any "did N ms pass since X" check — raw `millis() > lastMs + N` is rollover-unsafe (breaks after ~49.7 days) and inconsistent with the rest of the codebase. The helpers compute `now - lastMs` with unsigned subtraction, which wraps correctly.

## Typical agent workflows

### Flashing a device

1. `list_devices` → find the port + likely VID
2. `list_boards` → confirm the env, or use the known default for the hardware
3. `pio_flash(env=..., port=..., confirm=True)` for any arch, or `erase_and_flash(env=..., port=..., confirm=True)` for an ESP32 factory install

### Inspecting live node state

1. `device_info(port=...)` — short summary (node num, firmware version, region, peer count)
2. `list_nodes(port=...)` — full peer table (SNR, RSSI, pubkey presence, last_heard)
3. `get_config(section="lora", port=...)` — LoRa settings for cross-device comparison

Sequence these; don't parallelize on the same port.

### Testing a firmware change

1. Build locally: `pio run -e <env>`
2. Flash the test device: `pio_flash(env=..., port=..., confirm=True)`
3. Run the suite: `./mcp-server/run-tests.sh tests/<tier>` or `/test tests/<tier>`
4. On failure, open `mcp-server/tests/report.html` → `Meshtastic debug` section for the firmware log tail + device state dump
5. Iterate

### Debugging a flaky test

1. `/repro <test-node-id> [count]` — re-runs the test N times, diffs firmware logs between passes and failures
2. If the first attempt always fails and the rest pass, that's a state-leak pattern → suggest `--force-bake` or a clean device state, don't chase the first failure
3. If all N fail, this isn't a flake — it's a regression. Stop iterating and escalate to `/test` for full-suite context.

## Where to look

| Path                              | What's there                                                                                                             |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `src/`                            | Firmware C++ source (`mesh/`, `modules/`, `platform/`, `graphics/`, `gps/`, `motion/`, `mqtt/`, …)                       |
| `src/mesh/`                       | Core: NodeDB, Router, Channels, CryptoEngine, radio interfaces, StreamAPI, PhoneAPI                                      |
| `src/modules/`                    | Feature modules; `Telemetry/Sensor/` has 50+ I2C sensor drivers                                                          |
| `variants/`                       | 200+ hardware variant definitions (`variant.h` + `platformio.ini` per board)                                             |
| `protobufs/`                      | `.proto` definitions; regenerate with `bin/regen-protos.sh`                                                              |
| `test/`                           | Firmware unit tests (12 suites; `pio test -e native`)                                                                    |
| `mcp-server/`                     | Python MCP server + pytest hardware integration tests                                                                    |
| `mcp-server/tests/`               | Tiered pytest suite: `unit/`, `mesh/`, `telemetry/`, `monitor/`, `recovery/`, `ui/`, `fleet/`, `admin/`, `provisioning/` |
| `.claude/commands/`               | Claude Code slash command bodies                                                                                         |
| `.github/prompts/`                | Copilot prompt bodies (mirrors of the Claude Code ones)                                                                  |
| `.github/copilot-instructions.md` | **Primary agent instructions — read this**                                                                               |
| `.github/workflows/`              | CI pipelines                                                                                                             |
| `.mcp.json`                       | MCP server registration for Claude Code                                                                                  |

## Recovery one-liners

- **`userPrefs.jsonc` dirty after a test run?** Re-run `./mcp-server/run-tests.sh` once (pre-flight self-heals from the sidecar). If still dirty: `git checkout userPrefs.jsonc`.
- **nRF52 not responding?** `mcp__meshtastic__touch_1200bps(port=...)` drops it into the DFU bootloader, then `pio_flash` re-installs.
- **Device fully wedged (no DFU)?** `mcp__meshtastic__uhubctl_cycle(role="nrf52", confirm=True)` hard-power-cycles it via USB hub PPPS. Needs `uhubctl` installed (`brew install uhubctl` / `apt install uhubctl`); on Linux without udev rules, permission errors fail fast, so use `sudo uhubctl` yourself or configure udev access.
- **Port busy?** `lsof <port>` to find the holder. Usually a stale `pio device monitor` or zombie `meshtastic_mcp` process. Kill it.
- **Multiple MCP servers running?** `ps aux | grep meshtastic_mcp` — zombies hold ports. Kill all but the one your host spawned.
- **macOS: `LIBUSB_ERROR_BUSY` on a CH341 LoRa adapter?** A third-party WCH `CH34xVCPDriver` is claiming interface 0. Find the bundle ID with `ioreg -p IOUSB -l -w 0 | grep -B2 -A30 0x5512`, then `sudo kmutil unload -b <bundleID>`. Apple's bundled CH34x kext targets the CH340 UART (PID 0x7523), not the SPI bridge — it's never the culprit.

## Environment variables (test harness)

| Var                                  | Purpose                                                                                                                                                                                                    |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `MESHTASTIC_MCP_ENV_<ROLE>`          | Override PlatformIO env for a role (e.g. `MESHTASTIC_MCP_ENV_NRF52=rak4631-dap`). Default map: `nrf52→rak4631`, `esp32s3→heltec-v3`.                                                                       |
| `MESHTASTIC_MCP_SEED`                | PSK seed for the session test profile. Defaults to `mcp-<user>-<host>`.                                                                                                                                    |
| `MESHTASTIC_MCP_FLASH_LOG`           | File path to tee pio/esptool/nrfutil/picotool output. `run-tests.sh` sets this to `tests/flash.log` so the TUI can stream live flash progress.                                                             |
| `MESHTASTIC_MCP_TCP_HOST`            | `host` or `host:port` of a `meshtasticd` daemon (e.g. the `native-macos` build). Surfaces it in `list_devices` as `tcp://host:port` so `connect()`-based tools target it transparently. Default port 4403. |
| `MESHTASTIC_UHUBCTL_BIN`             | Absolute path to `uhubctl` binary. Default: PATH lookup.                                                                                                                                                   |
| `MESHTASTIC_UHUBCTL_LOCATION_<ROLE>` | Pin a role to a specific uhubctl hub location (e.g. `1-1.3`). Wins over VID auto-detection — use when multiple devices share a VID.                                                                        |
| `MESHTASTIC_UHUBCTL_PORT_<ROLE>`     | Pin a role to a specific hub port number. Required alongside `LOCATION_<ROLE>`.                                                                                                                            |
| `MESHTASTIC_UI_CAMERA_BACKEND`       | Camera backend for UI tier + `capture_screen` tool: `opencv` / `ffmpeg` / `null` / `auto` (default).                                                                                                       |
| `MESHTASTIC_UI_CAMERA_DEVICE`        | Generic camera device (index or path). Used by the UI tier when no per-role var is set.                                                                                                                    |
| `MESHTASTIC_UI_CAMERA_DEVICE_<ROLE>` | Per-role camera pinning (e.g. `MESHTASTIC_UI_CAMERA_DEVICE_ESP32S3=0` for the OLED-bearing heltec-v3).                                                                                                     |
| `MESHTASTIC_UI_OCR_BACKEND`          | OCR engine selection: `easyocr` / `pytesseract` / `null` / `auto` (default).                                                                                                                               |
| `MESHTASTIC_UI_TUI_CAMERA`           | Set to `1` to mount the live camera-feed panel in `meshtastic-mcp-test-tui`.                                                                                                                               |
