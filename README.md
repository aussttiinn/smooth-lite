# Smooth Lite

A minimal, **100% offline** fork of [Smooth](https://github.com/fursonek/smooth) for Windows 11.

Built in Rust with the Windows compositor — no browser engine, no background service, no account, no HTTP client, no telemetry, and no auto-updater.

## What's different from upstream Smooth

- **Completely offline:** `Win32_Networking_WinHttp` and `Devices_Geolocation` are removed from `Cargo.toml`, and `web.rs` / `place.rs` are physically deleted.
- **No auto-updater:** Release checking and binary downloading/swapping are removed. **Settings → About** displays your build version with *"Automatic updates are disabled"*.
- **No background clipboard monitoring:** `AddClipboardFormatListener`, clipboard history UI, secret scanner (`secrets.rs`), and OCR (`ocr.rs` / `Media_Ocr`) are removed. Manual `Ctrl+V` into Smooth's own text inputs still works.
- **No AI / weather / lyrics / GitHub integrations:** Removed from both the backend (`ask.rs`, `agents.rs`, `copilot.rs`, `opencode.rs`, `Win32_System_JobObjects`) and the **Settings** UI.
- **Bare 3-pill default layout** (all equal `40px` height when closed):
  1. **Settings / Clock pill** — local Wi-Fi/Ethernet status icon, volume, quick settings, and Date/Time.
     - Clicking **Date/Time** always opens the **Calendar + To-do** popup (no `.ics` file required; optional local `.ics` files can be added under **Settings → Calendars**).
     - **Quick Settings → Sound** includes **Microphone** controls (input device switcher, mute toggle, and volume slider).
  2. **Taskbar pill** — Start menu, local search, running/pinned apps, and live Alt+Tab switcher.
  3. **Notification dot pill** — minimal LED indicator dot:
     - **No notifications / blink off:** dim grayscale transparent dot.
     - **Unread notification:** blinks in a color based on the source app (customizable per app in **Settings → Notifications → Dot colors**, with configurable **Blink speed**: `Solid`, `Slow`, `Normal`, `Fast`).
     - **Do Not Disturb:** dimmed slashed bell icon.
     - Clicking opens **Notifications only** (Calendar, To-do, and Stash are separated/removed from it).
- **Native Windows toast banners suppressed** by default when `alerts.in_pill` is enabled (in normal mode, not `--try`).

## Build & Install

Requires Rust (`stable`, MSVC toolchain) and Windows 11.

```bash
# Test safely next to the normal Windows taskbar (makes no system changes)
cargo run --profile fast --bin smooth -- --try

# Build optimized release binary
cargo build --release --bin smooth

# Install to %LOCALAPPDATA%\Programs\Smooth\smooth.exe and launch
./target/release/smooth.exe --install
```

If updating an already-running copy, quit Smooth first (or stop it) before running `--install`.

## Uninstall

Uninstall **Smooth** from Windows **Installed apps**, or run:

```bash
"$LOCALAPPDATA/Programs/Smooth/smooth.exe" --uninstall
```

The Windows taskbar returns immediately, and it asks before deleting `%LOCALAPPDATA%\Smooth`.

## Configuration

Settings live locally at `%LOCALAPPDATA%\Smooth\config.toml` (or `%SMOOTH_HOME%\config.toml` if `SMOOTH_HOME` is set).

Example customization for notification dot colors and blink speed:

```toml
[alerts]
in_pill = true
only_ours = true
blink_speed = 700 # 0 = solid, 1200 = slow, 700 = normal, 350 = fast

[alerts.dot_colors]
bluebubbles = "#0A84FF"
discord = "#5865F2"
whatsapp = "#25D366"
```

## Upstream & License

Forked from [fursonek/smooth](https://github.com/fursonek/smooth) (version `0.7.1`).  
Licensed under the **GPL-3.0** ([LICENSE](LICENSE)). An independent project, not connected with Microsoft.
