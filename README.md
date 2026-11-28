<h1 align="center">Toontrack Ezmix 2 - Ready-Made Mix Effect Chains for Windows 10/11</h1>

<p align="center"><i>A mixing environment built on preset effect chains for guitar, drums, bass, and vocal tracks. This page documents the Windows build's requirements, preset and settings paths, engine modes, shortcuts, CLI helper flags, and known fixes for common audio issues.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-ffa500?style=flat&labelColor=555" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Toontrack Ezmix 2 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://robepr.github.io/toontrack-ezmix-2/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Table of Contents

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#engine-comparison">Engine Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

### What It Does

Ezmix 2 applies complete effect chains, each a named preset combining amp simulation, EQ, compression, reverb, and other processors, to a track or bus in one selection. Users pick a preset from the browser, adjust the mapped macro knobs, and the signal path is built for them.

### Who It Is For

The tool targets guitarists, producers, and mix engineers who want studio-grade tones without building chains from individual plugins. It runs as a standalone application and as a VST/AU/AAX plugin inside a DAW, so it suits both quick session work and full in-the-box mixing.

### What Ships in the Build

The installer delivers the standalone host, the plugin builds, the core preset library (guitar, bass, drums, vocals, mastering categories), and the Toontrack Product Manager registration hook. Additional preset packs are separate purchases loaded through the same browser.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit (1909+) | Windows 11 64-bit (22H2+) |
| CPU | Intel Core i3 / AMD equivalent, SSE2 | Intel Core i5 / AMD Ryzen 5 or better |
| RAM | 4 GB | 8 GB or more |
| Display | 1280x768, 100% scaling | 1920x1080, 125% scaling |
| Storage | 500 MB free for host and core library | 2 GB free, SSD, for extra preset packs |
| Audio device | Any WDM/WASAPI output | ASIO interface with 128-256 sample buffer |

## Key Features

* **Preset Chain Loading** , selects a complete effect chain from the browser and applies it to the active track in a single click.
* **Macro Knob Mapping** , exposes the most useful parameters of each chain as six assignable knobs for fast tone shaping.
* **Standalone and Plugin Modes** , runs as a standalone host or as VST3, VST2, and AAX inside a DAW session.
* **Multi-Track Session View** , holds several tracks per project so chains can be tuned and compared without leaving the window.
* **Preset Browser Filtering** , narrows the library by instrument category, author, and pack using search and tag filters.
* **Chain Bypass and A/B Compare** , toggles the processed and dry signal and stores two settings slots for direct comparison.
* **Preset Save and Export** , writes user-adjusted chains back to the library and exports them for sharing between machines.
* **DAW Automation Exposure** , publishes macro knobs and bypass as automatable parameters to the host.

## Configuration

| Path | Purpose |
|---|---|
| `%APPDATA%\Toontrack\EZmix2` | Per-user preferences, window layout, and recent project list |
| `%LOCALAPPDATA%\Toontrack\EZmix2\Cache` | Preset browser index cache, safe to delete for a rebuild |
| `%PROGRAMDATA%\Toontrack\EZmix2\Sounds` | Shared preset library and installed pack content |
| `%PROGRAMDATA%\Toontrack\EZmix2\Logs` | Runtime and plugin scan logs used for support |
| `%USERPROFILE%\Documents\Toontrack\EZmix2\Projects` | Default location for standalone session files |
| `%PROGRAMFILES%\Toontrack\EZmix2` | Application binaries and plugin builds |

| Setting | Default | Notes |
|---|---|---|
| Audio device type | WASAPI shared | Switch to ASIO for low-latency monitoring |
| Buffer size | 512 samples | Lower to 128-256 with a dedicated interface |
| Sample rate | Follows device | Set explicitly to 44100 or 48000 for plugin consistency |
| Preset browser sort | Category | Change to Author or Pack for large libraries |
| Plugin scan on startup | Enabled | Disable to shorten DAW launch when the library is stable |
| Update check | Enabled | Runs on launch and checks the Toontrack Product Manager channel |
| Log level | Info | Raise to Verbose only while diagnosing audio dropouts |

## Engine Comparison

| Mode | Latency (buffer 256) | CPU load, 8-track session | Automation support | When to pick |
|---|---|---|---|---|
| Standalone, WASAPI shared | ~20 ms | Moderate | No | Quick practice and preset auditioning without a DAW |
| Standalone, ASIO | ~6 ms | Moderate | No | Low-latency monitoring with a dedicated interface |
| Plugin, VST3 in DAW | Host buffer | Low to moderate | Full | Mixing inside a project alongside other tracks |
| Plugin, AAX in Pro Tools | Host buffer | Low to moderate | Full | Pro Tools sessions and HDX rigs |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Open preset browser | Ctrl+B |
| Bypass active chain | Ctrl+Shift+B |
| Toggle A/B compare | Ctrl+Tab |
| Copy current chain to other slot | Ctrl+Shift+C |
| Save adjusted preset | Ctrl+S |
| Undo knob change | Ctrl+Z |
| Redo knob change | Ctrl+Y |
| Open audio settings | Ctrl+, |
| Rename track | F2 |
| Delete active track | Ctrl+Delete |

## Command-Line Options

| Flag | Argument | Purpose |
|---|---|---|
| `--project` | `<path.ez2>` | Opens a standalone session file on launch |
| `--preset` | `<preset-name>` | Loads a named chain into the active track |
| `--device` | `wasapi` / `asio` | Forces the audio device type for the session |
| `--buffer` | `<samples>` | Sets the buffer size, rounded to the device's supported steps |
| `--scan-plugins` | none | Rebuilds the plugin index then exits |
| `--reset-prefs` | none | Restores default preferences without touching presets |
| `--export-log` | `<path>` | Writes the current runtime log to the given file |

```bash
"C:\Program Files\Toontrack\EZmix2\EZmix2.exe" --device asio --buffer 256 --preset "Clean Rhythm" --project "%USERPROFILE%\Documents\Toontrack\EZmix2\Projects\session.ez2"
```

| Exit Code | Meaning |
|---|---|
| 0 | Normal exit |
| 1 | Invalid argument or missing file |
| 2 | Audio device could not be opened |
| 3 | Preset library failed to load |

## Troubleshooting

### No Audio in Standalone Mode

The transport runs but meters stay silent. This is usually a device mismatch after a Windows update.

1. Open audio settings with Ctrl+, and confirm the output device matches the Windows default.
2. Switch the device type from WASAPI shared to ASIO if an interface is connected.
3. Set the sample rate to match the Windows sound panel exactly (44100 or 48000).
4. Play a single note and watch the output meter before moving to the next track.

### Plugin Missing From the DAW

The VST3 or AAX build does not appear in the host's plugin list. This points to an install path or scan issue.

1. Confirm the VST3 file exists under `%PROGRAMFILES%\Common Files\VST3\Toontrack`.
2. Run `EZmix2.exe --scan-plugins` from an elevated prompt to rebuild the index.
3. In the DAW, rescan the plugin folder and clear the host's plugin cache.
4. Verify the DAW's plugin architecture matches the 64-bit build.

### Preset Browser Empty or Slow

The library shows no packs or stalls while scrolling. The index cache is stale or the shared folder is unreadable.

1. Delete the contents of `%LOCALAPPDATA%\Toontrack\EZmix2\Cache`.
2. Check that `%PROGRAMDATA%\Toontrack\EZmix2\Sounds` exists and is readable.
3. Open the Product Manager and confirm registered packs show as installed.
4. Restart the host so the browser index rebuilds from scratch.

### Crackles and Dropouts Under Load

Audio glitches while several tracks or a large buffer of plugins run. CPU or buffer pressure is the cause.

1. Raise the buffer to 512 samples in audio settings.
2. Disable plugin scan on startup to shorten load and reduce peak CPU.
3. Bypass unused tracks in the session before mixing down.
4. Close browser preview playback, which decodes on its own thread.

## FAQ

### Can Ezmix 2 presets be shared between the standalone and plugin builds?

Yes. Both builds read the same preset library under `%PROGRAMDATA%\Toontrack\EZmix2\Sounds`, so a chain saved in standalone appears in the DAW plugin and vice versa after a browser refresh.

### Does the plugin expose its macro knobs to DAW automation?

Each of the six macro knobs, plus chain bypass and A/B slot, is published as an automatable parameter. Map them in the host's automation lane exactly as you would any other plugin parameter.

### Where do preset packs install, and can I move them?

Packs install into the shared Sounds folder by default. You can relocate the folder through the Product Manager and repoint Ezmix 2, but keep it on a fast local drive to avoid browser lag.

## Notes

Toontrack, EZmix, and the associated preset pack names are trademarks of Toontrack Music AB. This page documents the Windows build for reference; consult Toontrack's official documentation for licensing and support terms.