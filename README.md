# Audio Output Monitor for DankMaterialShell

A DankBar widget that shows applications currently or recently using audio output through PipeWire/PulseAudio.

## Features

- Displays the number of active audio applications in DankBar
- Shows application name, media stream, PID, mute state, and activity time
- Retains recent activity so short notification sounds can be identified afterward
- Resolves common Chromium audio helpers back to their host application, including Steam, QQ Music, and WeChat
- Falls back to PipeWire node metadata for native applications such as Telegram that do not publish an application name
- Captures short-lived streams directly from `pw-mon` events, with periodic `pactl` polling for active-state reconciliation
- Tracks PipeWire node removal so paused or closed streams leave ACTIVE state immediately
- Samples each stream's PCM data and records it only after detecting real non-silent audio
- Updates relative activity times continuously while the popout is open
- Supports horizontal and vertical DankBar layouts

## Requirements

- DankMaterialShell
- PipeWire with `pw-mon`, `pactl`, `parec`, and Python 3

## Installation

```bash
git clone https://github.com/thiswod/dank-audio-output-monitor.git \
  ~/.config/DankMaterialShell/plugins/audioOutputMonitor
dms restart
```

Open **Settings > Plugins**, enable **Audio Output Monitor**, then add `audioOutputMonitor` to a DankBar section under **Dank Status Bar > Widgets**.

## Usage

The bar pill displays `Audio` while idle and the number of active applications while audio is playing. Click it to inspect current and recent output activity. Use the refresh button to update immediately or the clear button to remove inactive history.
