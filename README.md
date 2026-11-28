<h1 align="center">Media Encoder 2026 - Batch Video and Audio Transcoding on Windows 10/11</h1>

<p align="center"><i>Media Encoder 2026 is a Windows 10/11 transcoding and compression tool for editors, post-production staff, and power users who need repeatable delivery files. This page documents requirements, configuration paths, presets, shortcuts, CLI flags, and fixes for common export failures.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-dc2626?style=flat" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Media Encoder 2026 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://rashid-chopra38.github.io/media-encoder-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Table of Contents

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#format-comparison">Format Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Media Encoder 2026 accepts source sequences and asset files from editing applications and re-encodes them into broadcast, web, and social delivery formats. It runs as a standalone queue worker or as a watched-folder service.

### What It Does

The application ingests a source, applies a preset or custom encoding profile, and writes an output file to a destination with optional sidecar metadata. Jobs can be chained so a single source fans out to multiple platform presets.

### Who It Is For

Post-production coordinators, social media teams, and broadcast operators use it to normalize deliverables. Editors on Windows 10/11 rely on it for unattended overnight queues and consistent H.264/H.265/ProRes outputs.

### What Ships in the Build

The installer bundles the transcode engine, the preset library, the watch-folder helper, and the command-line runner. Hardware encode paths for NVENC, QSV, and AMF are included and detected at first launch.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 21H2 (64-bit) | Windows 11 23H2 (64-bit) |
| CPU | 4-core x86-64, SSE4.2 | 8-core x86-64, AVX2 |
| RAM | 8 GB | 32 GB |
| GPU or display | DX11 GPU, 1280x768 | DX12 GPU with NVENC/QSV/AMF, 1920x1080 |
| Storage | 20 GB free on system drive | NVMe scratch volume, 200 GB free |
| Export engine | Software H.264 only | Hardware H.264/H.265, ProRes 422 HQ |

## Key Features

* **Preset Library** , ships with platform-tuned H.264, H.265, and ProRes presets for web, broadcast, and social delivery.
* **Watch Folders** , monitors a directory and encodes new files automatically using a bound preset.
* **Hardware Encode Detection** , selects NVENC, QSV, or AMF at job start and falls back to x264 when unavailable.
* **Source Chaining** , accepts project-authored sequence references from supported editing apps via the queue bridge.
* **Multi-Output Jobs** , writes several renditions from a single decode pass when presets share resolution and codec family.
* **Preset Metadata Injection** , writes title, copyright, and loudness tags into the output container.
* **Loudness Normalization** , applies ITU-R BS.1770 measurement and gain adjustment for broadcast deliverables.
* **Queue Persistence** , resumes incomplete jobs after an unexpected shutdown or driver reset.

## Configuration

| Path | Purpose |
|------|---------|
| `%APPDATA%\MediaEncoder2026\` | Per-user preferences, keymap, and recent queue list |
| `%APPDATA%\MediaEncoder2026\Presets\` | User-authored and imported `.epr` preset files |
| `%LOCALAPPDATA%\MediaEncoder2026\Cache\` | Preview thumbnails, waveform cache, and conform scratch |
| `%LOCALAPPDATA%\MediaEncoder2026\Logs\` | Rolling job and engine logs (7-day retention) |
| `%PROGRAMDATA%\MediaEncoder2026\WatchFolders\` | Machine-wide watch-folder definitions and drop targets |
| `%PROGRAMDATA%\MediaEncoder2026\Presets\` | Shared preset library pushed by administrators |

| Setting | Default | Notes |
|---------|---------|-------|
| Update channel | Stable | Switch to Beta under Preferences > Updates |
| Hardware encode preference | Auto | Force NVENC, QSV, AMF, or Software per user |
| Watch-folder polling interval | 5000 ms | Increase on network shares to reduce scan load |
| Concurrent job limit | 2 | Raise only when RAM and GPU VRAM allow |
| Log verbosity | Info | Set to Debug for codec-level diagnostics |
| Telemetry | On (anonymous) | Toggle off under Preferences > Privacy |
| Run at login | Off | Enables tray watcher without launching the UI |

## Format Comparison

| Format | Typical bitrate (1080p) | Relative CPU % | Hardware support | When to pick |
|--------|-------------------------|---------------|------------------|--------------|
| H.264/AAC | 8 to 16 Mbps | 100 (baseline) | NVENC, QSV, AMF | Web and social uploads with broad playback |
| H.265/AAC | 5 to 10 Mbps | 140 (software) | NVENC, QSV, AMF | Smaller files at equal quality, modern players |
| ProRes 422 HQ | 220 Mbps | 60 | Software only | Broadcast and edit-ready intermediates |
| ProRes 422 Proxy | 45 Mbps | 45 | Software only | Offline review and low-bandwidth transfer |
| MPEG-2 (XDCAM) | 50 Mbps | 90 | Software only | Legacy broadcast delivery |

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Open a source file | `Ctrl+I` |
| Add current source to queue | `Ctrl+Q` |
| Start or pause queue | `Ctrl+Return` |
| Stop current job | `Ctrl+.` |
| Duplicate selected queue item | `Ctrl+D` |
| Apply preset to selection | `Ctrl+Shift+P` |
| Open Preferences | `Ctrl+,` |
| Reveal output in Explorer | `Ctrl+Shift+R` |
| Toggle watch-folder service (tray) | `Ctrl+Alt+W` |
| Show queue window from tray | `Double-click tray icon` |

## Command-Line Options

| Flag | Argument | Purpose |
|------|----------|---------|
| `-i` | file path | Source file or project sequence to encode |
| `-o` | file path | Output destination path or directory |
| `-p` | preset name or path | Apply a bundled or user preset |
| `-format` | `h264,h265,prores,mp2` | Override the container and codec family |
| `-watch` | directory path | Run the headless watch-folder service |
| `-loudness` | `-23`, `-16`, `-14` | Apply target loudness normalization |
| `-threads` | integer | Limit encoder worker threads |
| `-log` | path | Write a job-specific log file to the given location |

```
"MediaEncoderCLI.exe" -i "D:\dailies\scene01.mxf" -o "D:\out\scene01.mp4" -p "Web 1080p H.264" -loudness -16 -log "D:\out\scene01.log"
```

| Exit Code | Meaning |
|-----------|---------|
| 0 | Job completed successfully |
| 2 | Invalid argument or missing preset |
| 5 | Source could not be decoded |
| 7 | Output write failed (path permissions or disk full) |
| 9 | Hardware encoder unavailable and fallback disabled |

## Troubleshooting

### Queue stalls at 0% with hardware encoder selected

The job holds at 0% because the GPU driver rejected the encode session or another app holds the encoder slot.

1. Close other apps that use NVENC or QSV (OBS, streaming tools, other NLEs).
2. Set Hardware encode preference to Auto, then restart the queue.
3. Update the GPU driver to a Studio or Adrenalin branch build.
4. If the stall persists, force Software encode for the affected preset.

### Watch folder does not pick up dropped files

New files appear in the folder but no job is created in the watched queue.

1. Confirm the folder path in `%PROGRAMDATA%\MediaEncoder2026\WatchFolders\` matches the actual drop location.
2. Verify the polling interval is not set below the network share's write-flush delay.
3. Check that the dropped files match a supported container extension.
4. Restart the tray watcher service and re-drop one test file.

### Output audio is quieter or louder than expected

Rendered files clip or sit below the expected broadcast or social target.

1. Inspect the active preset for a loudness normalization entry.
2. Confirm the target value matches the destination platform, for example `-16` for web and `-23` for broadcast.
3. Rerun one short test clip with `-loudness` and compare the measured value against target.
4. Remove any duplicate gain stages applied upstream in the source project.

### Hardware encode produces corrupted frames on longer exports

Short clips encode fine, but files beyond a few minutes show macroblocking or frame repeats.

1. Update the GPU driver and confirm the encoder error logs under `%LOCALAPPDATA%\MediaEncoder2026\Logs\`.
2. Reduce Concurrent job limit to 1 so only one encoder session is active.
3. Disable `Lookahead` and `B-frames` for the affected hardware preset.
4. Fall back to Software encode until the driver branch is patched.

## FAQ

### Can Media Encoder 2026 encode files without an editing application?

Yes. The standalone queue, watch-folder service, and CLI accept source media directly and apply any installed preset. The queue bridge is only needed when you want to pull sequences from a supported editing host.

### Does the CLI share the same preset library as the desktop UI?

The CLI reads bundled presets from the install directory and user presets from `%APPDATA%\MediaEncoder2026\Presets\`. Machine-wide presets under `%PROGRAMDATA%\MediaEncoder2026\Presets\` are also visible unless a per-user preset with the same name exists.

### Can I run multiple watch folders with different presets?

Yes. Each entry in `%PROGRAMDATA%\MediaEncoder2026\WatchFolders\` binds one folder to one preset, so separate drop targets can encode to different codecs and destinations. Ensure each target has its own output directory to avoid filename collisions.

## Notes

Media Encoder 2026 is a Windows application distributed by its publisher. Product names, codecs, and platform marks such as NVENC, QSV, AMF, ProRes, XDCAM, and H.264/H.265 are the property of their respective owners.