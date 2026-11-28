<h1 align="center">Plugin Alliance Brainworx Bx Digital V3 - Stereo Mastering and M/S Processor for Windows 10/11</h1>

<p align="center"><i>Bx Digital V3 is a mastering-grade stereo and mid-side processor used by mix and mastering engineers to correct tonal balance, tighten mono compatibility, and polish finished tracks. This page documents the Windows build: system requirements, configuration paths, M/S engine modes, shortcuts, CLI switches for the offline helper, and troubleshooting.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-4c9a2a?style=flat&labelColor=555" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-0a65c2?style=flat&labelColor=555" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Plugin Alliance Brainworx Bx Digital V3 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://red-old-code.github.io/plugin-alliance-brainworx-bx-digital-v3/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#engine-comparison">Engine Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Bx Digital V3 splits the stereo field into mid and side components, processes each with independent EQ and dynamics, then recomposes the signal with user-controlled stereo width and mono-fold behavior. The sections below cover the shipped build rather than the marketing description.

### What It Does

The plugin inserts on a stereo master bus and exposes two parallel processing lanes: one centered (M) and one side-only (S). Each lane carries a five-band tonal EQ, a per-lane M/S balance control, and a correlation meter that flags phase problems before export.

### Who It Is For

Mixing engineers doing stem-level polish, mastering engineers preparing a release master, and post mixers who need to verify how a stereo bed collapses to mono for broadcast or club playback. A single-instance workflow on the master bus is the common case.

### What Ships in the Build

The Windows installer delivers the VST3, VST2, and AAX plugin binaries, the Bx Digital offline scan helper (`bxdigital-cli.exe`), a preset library in `.bxpreset` format, and the Plugin Alliance Installation Manager stub for license activation.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 21H2 (64-bit) | Windows 11 23H2 (64-bit) |
| CPU | 2 cores, SSE4.2 | 4 cores or higher, AVX2 |
| RAM | 4 GB | 16 GB |
| Display | 1280x800, 100% scaling | 1920x1080, 125% or 150% scaling |
| Storage | 250 MB for binaries and presets | 1 GB for presets, IRs, and offline render cache |
| Host | Any VST3 or AAX host, 64-bit | Host with sidechain-capable master insert |

## Key Features

* **Mid-Side Split Engine** , routes mid and side components to independent EQ, dynamics, and gain stages with per-lane solo and mute.
* **Five-Band Tonal EQ per Lane** , shapes low, low-mid, mid, high-mid, and air bands with proportional-Q response and a per-band bypass.
* **Mono Compatibility Meter** , displays real-time correlation and a cumulative mono-fold level to expose phase cancellation before release.
* **Stereo Width Control** , adjusts side-gain from 0% (mono collapse) to 150% without altering the mid lane.
* **Delta and Listen Modes** , isolates the processing difference for A/B against the dry signal on the same insert.
* **Preset Manager** , stores full plugin states in `.bxpreset` files and exposes a host-agnostic browser with categories.
* **Offline Analysis Helper** , runs correlation, LUFS, and true-peak scans on rendered WAV files via `bxdigital-cli.exe`.
* **Undo History** , tracks parameter changes per instance and restores them across host sessions.

## Configuration

| Path | Purpose |
|------|---------|
| `%PROGRAMFILES%\Plugin Alliance\Bx Digital V3\` | Plugin binaries (VST3, VST2, AAX) and `bxdigital-cli.exe` |
| `%PROGRAMDATA%\Plugin Alliance\Bx Digital V3\` | Licenses, machine ID cache, shared preset library |
| `%APPDATA%\Plugin Alliance\Bx Digital V3\` | Per-user settings, undo history, meter calibration profiles |
| `%LOCALAPPDATA%\Plugin Alliance\Bx Digital V3\Cache\` | Waveform and scan caches for the offline helper |
| `%LOCALAPPDATA%\Plugin Alliance\Bx Digital V3\Logs\` | Rotating runtime logs (`bxdigital.log`) |
| `%USERPROFILE%\Documents\Bx Digital V3\Presets\` | User-saved `.bxpreset` files |

| Setting | Default | Notes |
|---------|---------|-------|
| Mono-fold mode | Sum (M+S) | Switch to Difference or Mid-only for broadcast checks |
| Meter ballistics | 300 ms | Options: 150 ms, 300 ms, 600 ms, PPM |
| Oversampling | 4x | Up to 16x; raises CPU roughly linearly |
| Undo depth | 32 steps | Range 8 to 256; higher values grow the history file |
| Auto-scan on render | Off | When on, `bxdigital-cli.exe` scans the host's export folder |
| Update channel | Stable | Options: Stable, Beta; Beta requires re-auth |
| Telemetry | Off | Anonymous usage stats only; no audio or filenames leave the machine |

## Engine Comparison

| Engine | Oversampling | Latency (samples) | Relative CPU | Best For |
|--------|--------------|-------------------|--------------|----------|
| Low Latency | 1x | 0 | 1.0x | Tracking and live overdubs |
| Standard | 4x | 128 | 1.6x | Mix bus polish |
| Mastering | 8x | 512 | 2.8x | Release masters and stem interchange |
| Render | 16x | Offline only | n/a | Offline helper scans and archival exports |

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Bypass entire plugin | Ctrl+B |
| Toggle M/S solo between lanes | Ctrl+M |
| Toggle Delta (processing difference) | Ctrl+D |
| Reset all parameters to defaults | Ctrl+Shift+R |
| Open preset browser | Ctrl+P |
| Save current state as preset | Ctrl+Shift+S |
| Copy all parameter values to clipboard | Ctrl+Alt+C |
| Paste parameter values from clipboard | Ctrl+Alt+V |
| Switch A/B snapshot | Alt+1 through Alt+4 |
| Increase / decrease stereo width | Ctrl+Arrow Up / Ctrl+Arrow Down |

## Command-Line Options

| Flag | Argument | Purpose |
|------|----------|---------|
| `-i` | `path.wav` | Input WAV or AIFF file for offline scan |
| `-o` | `path.wav` | Output file for rendered mono-fold check or true-peak limit |
| `-m` | `sum\|diff\|mid` | Mono-fold method used during scan |
| `-l` | `lufs` | Report integrated loudness alongside correlation |
| `-t` | `peak` | Report true-peak and inter-sample peak |
| `-e` | `engine` | Select engine: `ll`, `std`, `master`, `render` |
| `-r` | `48000` | Override sample rate for resampling before scan |
| `--json` | none | Emit scan results as structured JSON to stdout |

```bash
bxdigital-cli.exe -i "C:\Exports\master_v7.wav" -m sum -l lufs -t peak -e master --json
```

| Exit Code | Meaning |
|-----------|---------|
| 0 | Scan completed, results emitted |
| 2 | Input file missing or unreadable |
| 3 | Sample rate not supported by selected engine |
| 4 | License check failed |
| 5 | Output write failed (permissions or path) |

## Troubleshooting

### Plugin Does Not Appear in Host
After installation, the plugin is missing from the host's plugin list, usually because the VST3 folder was not scanned.

1. Confirm the binaries exist under `%PROGRAMFILES%\Plugin Alliance\Bx Digital V3\`.
2. Open the host's plugin manager and add the standard VST3 path (`C:\Program Files\Common Files\VST3`).
3. Force a rescan with the host's "Rescan all" option, not just a delta scan.
4. If the host is 32-bit, note that Bx Digital V3 ships 64-bit only and will not appear.
5. Check `%LOCALAPPDATA%\Plugin Alliance\Bx Digital V3\Logs\bxdigital.log` for scan-time errors.

### Correlation Meter Reads Negative on a Stereo Master
The meter stays below zero across most of the track, indicating phase issues that may collapse badly on mono playback.

1. Switch mono-fold mode to Sum and listen for level loss compared to stereo.
2. Solo the side lane and sweep the low-mid band to locate the offending content.
3. Reduce side gain on the affected band, or narrow stereo width globally below 100%.
4. Run `bxdigital-cli.exe -m sum` on the exported file to confirm the fold is acceptable offline.

### Offline Helper Fails With Exit Code 2
`bxdigital-cli.exe` reports the input file unreadable even though it plays in a media player.

1. Check the path for trailing spaces or non-ASCII characters, and quote the argument.
2. Confirm the file is a PCM or float WAV/AIFF; compressed or RF64 variants are not supported.
3. Test with a short rendered bounce to confirm the file, not the path.
4. Verify the current user has read access to `%PROGRAMDATA%\Plugin Alliance\Bx Digital V3\`.

### Undo History Lost After Host Restart
Parameter changes are not restored when reopening the session, usually because the history file was not written.

1. Confirm write access to `%APPDATA%\Plugin Alliance\Bx Digital V3\`.
2. Reduce undo depth in settings if the history file exceeds the host's plugin-state limit.
3. Save the host project explicitly after edits, not just the plugin preset.
4. Delete the stale history file and let the plugin recreate it on next save.

## FAQ

### Does Bx Digital V3 process the mid and side lanes in series or in parallel?
The lanes are processed in parallel: the input is split, each lane is EQ'd and gain-staged independently, then the result is recomposed. Solo, mute, and delta controls act on the post-split lanes, so toggling a lane does not audibly reset the other.

### Can I use Bx Digital V3 on individual tracks rather than the master bus?
Yes, but the correlation meter and mono-fold check are calibrated for stereo content, so on mono sources they read as fully correlated by definition. Use the plugin on stems in stereo and keep the mono-fold check for the master insert.

### Does the offline helper run without the plugin host open?
Yes, `bxdigital-cli.exe` runs standalone and only requires a valid license in `%PROGRAMDATA%\Plugin Alliance\Bx Digital V3\`. It does not load the VST3 or contact the host, so it is safe to run from a script or scheduled task.

## Notes

Bx Digital, Plugin Alliance, and Brainworx are trademarks of their respective owners. Bx Digital V3 is a commercial product; this page documents the Windows build and its helper binary. Refer to the vendor's release notes for version-specific behavior.