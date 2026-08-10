# Fader integration baseline

Fader is being developed as a derivative work of Background Music.

## Upstream

- Upstream: https://github.com/kyleneideck/BackgroundMusic
- Base commit: 8c25450e9b0d3867417c4872018b03fb30c0c85c
- Integration branch: fader-integration
- License: GPL-2.0-or-later. Keep upstream copyright notices and include complete corresponding source when distributing Fader.

## Verified locally

On Apple Silicon with the locally installed Xcode, the following Debug builds completed without installing a driver or changing the default audio device:

1. PublicUtility
2. Background Music Device.driver
3. Background Music.app

## Migration sequence

1. Preserve the existing Background Music HAL driver and its real-time I/O model. Do not replace it with timer-driven Swift processing.
2. Add Fader-specific device names, app-channel metadata and controls to the existing driver/app protocol.
3. Replace the legacy UI with Fader's SwiftUI console while keeping the proven per-process volume path until an equivalent Fader engine is tested.
4. Add independent MASTER and MONITOR output paths with a persistent resampler per physical device.
5. Add Fader Microphone only after the loopback path and its acceptance tests are stable.

No driver installation is authorized by this document. Installation and audio tests require explicit user confirmation because they change global macOS audio state.
