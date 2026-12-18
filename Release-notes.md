# Aura v1.0.0

This is the first public release of Aura, a floating playback capsule for Apple Music on macOS. The compact view shows what’s playing. Hover to reveal playback controls, a seek bar, and playback time.

- See the current track, artist, and available artwork.
- Play, pause, skip tracks, and seek from the expanded capsule.
- Choose Liquid Glass or Dark appearance and optionally launch Aura at login.
- Try the controls in a short, optional Welcome walkthrough with fictional tracks.

Aura is closed-source freeware for personal use. The end user license is included in the repository.

## Requirements

Apple Silicon, macOS 26.0 or later, and Apple Music in the macOS Music app.

Aura currently supports Apple Music only. Spotify and other music players are not supported.

## Download

1. [Download Aura](https://github.com/vadimba7/Aura/releases/download/v1.0.0/Aura-v1.0.0-arm64.dmg) and open the DMG.
2. Drag **Aura** to **Applications**, then eject the disk image.
3. Open **Aura** from Applications. In Welcome, select **Allow Access** and approve the macOS prompt to control Music.

The app is ad-hoc signed and has no Apple notarization. If macOS blocks Aura on first launch, follow the [Gatekeeper instructions in the README](https://github.com/vadimba7/Aura#first-launch-and-gatekeeper).

### Optional: Verify Download Integrity

Download the [SHA-256 checksum file](https://github.com/vadimba7/Aura/releases/download/v1.0.0/Aura-v1.0.0-arm64.dmg.sha256) and save it in the same folder as the DMG. In Terminal, go to that folder and run:

```sh
shasum -a 256 -c Aura-v1.0.0-arm64.dmg.sha256
```

A match returns `Aura-v1.0.0-arm64.dmg: OK`. If verification fails, download the files again from the official release.

Album artwork can occasionally be unavailable for playlist or catalog streams. Playback controls and track information are still available.
