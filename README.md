# Aura

![Aura app icon](docs/aura-icon.png)

Aura is a lightweight macOS companion for Apple Music. It puts the current track and playback controls in a floating capsule and runs in the background.

**[Download Aura](https://github.com/vadimba7/Aura/releases/download/v1.1.0/Aura-v1.1.0-arm64.dmg)**

Aura is closed-source freeware for personal use.

## Why I built Aura

I started Aura with a simple idea. I wanted to see what was playing in Apple Music without switching to the Music app. The idea became a small floating capsule. As Aura grew, I added playback controls, seeking, and a short walkthrough so people could try the controls before connecting Music.

I wanted the capsule to stay simple at a glance and open up naturally on hover. I spent time refining how it expands and collapses, how long track titles scroll, and how Liquid Glass looks as the capsule moves.

My goal was never to replace Apple Music, but to complement it without adding unnecessary complexity.

## Features

- See the track title, artist, and album artwork at a glance.
- Hover over the capsule to reveal previous and next track, play and pause, a seek bar, and playback time.
- Choose the Liquid Glass or Dark appearance.
- Use the optional Welcome walkthrough to try the controls with fictional tracks.
- Open Aura again from Applications to access settings, show the capsule, or enable Launch at Login.

### Hover to Reveal

When the capsule is hidden, move the pointer **up from below into the center of the macOS menu bar**. Aura shows the compact capsule below the menu bar, centered on the display where the pointer entered. Moving sideways along the menu bar keeps Aura hidden. This works on your Mac display and on an iPad used as an extended display with Sidecar.

## System Requirements

- A Mac with Apple Silicon
- macOS 26.0 or later
- Apple Music in the macOS Music app, with permission for Aura to control it through macOS Automation

Aura currently supports Apple Music only. Spotify and other music players are not supported.

## Install

1. [Download Aura](https://github.com/vadimba7/Aura/releases/download/v1.1.0/Aura-v1.1.0-arm64.dmg) and open the DMG.
2. Drag **Aura** to **Applications**, then eject the disk image.
3. Open **Aura** from Applications. In Welcome, select **Allow Access** and approve the macOS prompt to control Music. You can try the walkthrough or select **Get Started** at any time.

### First Launch and Gatekeeper

The release is ad-hoc signed and has no Apple notarization. macOS may block the first launch. If you downloaded Aura from the official release and trust it, attempt to open Aura, then go to **System Settings → Privacy & Security** and select **Open Anyway** for Aura if macOS offers it. Review the prompt and approve the exception for Aura. Keep Gatekeeper enabled and follow any restrictions on a managed Mac. [Apple’s first-launch guidance](https://support.apple.com/en-us/102445)

To review Music access later, open **System Settings → Privacy & Security → Automation** and look for Aura.

### Optional: Verify Download Integrity

Download the [SHA-256 checksum file](https://github.com/vadimba7/Aura/releases/download/v1.1.0/Aura-v1.1.0-arm64.dmg.sha256) and save it in the same folder as the DMG. In Terminal, go to that folder and run:

```sh
shasum -a 256 -c Aura-v1.1.0-arm64.dmg.sha256
```

A match returns `Aura-v1.1.0-arm64.dmg: OK`. If verification fails, download the files again from the official release.

## Screenshots

| Welcome | Expanded capsule with demo playback |
| --- | --- |
| ![Aura welcome screen with the compact capsule and the Hover to explore prompt](docs/screenshots/welcome.png) | ![Aura welcome screen with an expanded capsule showing playback controls and the Drag to seek prompt](docs/screenshots/expanded-capsule.png) |

## Known Limitations

**Album Artwork**

Album artwork works best with tracks saved to your Apple Music library. Artwork for tracks streamed directly from Apple Music playlists or the catalog may occasionally be unavailable due to limitations of the macOS Music automation interface.

Playback controls and track information remain available even when artwork is missing.

## Feedback

If you try Aura, I’d like to hear how it fits into your day. Use [GitHub Issues](https://github.com/vadimba7/Aura/issues) to share feedback, report bugs, or suggest technical improvements. For a bug report, please include your macOS version, what you expected, and the steps that led to the issue.

## License

See the [Aura End User License Agreement](LICENSE.md) for the terms of personal use.
