# Spotify Now Playing Kiosk

A Raspberry Pi Spotify Connect display for a stereo system, with a custom HTML, CSS, and JavaScript interface.

**Project:** built, June–August 2026. This repository contains the recovered display front-end. The Pi configuration and go-librespot deployment files are not included.

## What it does

- Displays live album artwork, track, artist, and album metadata.
- Shows elapsed and remaining playback time, progress, and volume.
- Derives ambient background colors from album art.
- Uses track-change transitions and a full-screen layout with a hidden cursor.
- Reads go-librespot status over HTTP and events over WebSocket.

The animated equalizer is decorative; it does not analyze live audio.

## Architecture

```text
Spotify Connect → go-librespot on Raspberry Pi → stereo receiver
                          │
                 HTTP status + WebSocket events
                          ↓
                 nowplaying.html → LCD kiosk
```

## Source

[Open the front-end source](nowplaying.html). The implementation uses port 3678, the `/status` endpoint, and `/events` WebSocket feed. It chooses the page hostname as its API host, or localhost when opened as a file.

## Running the recovered front-end

1. Run a compatible go-librespot installation on the Raspberry Pi and enable its HTTP/WebSocket API.
2. Put `nowplaying.html` on the Pi and serve its directory, for example with `python3 -m http.server 8080`.
3. Open `http://localhost:8080/nowplaying.html` in a browser on that Pi.
4. Connect Spotify playback to the go-librespot endpoint.

The API host is derived from the browser URL. Serving the page from a different machine requires adapting the API configuration and any cross-origin settings. The current code uses HTTP and WS; HTTPS hosting needs a compatible secure API/proxy arrangement.

The original project booted directly into a Linux kiosk. Autostart files are not recovered here. Google Fonts is an external resource.

## Hardware and stack

Raspberry Pi 4 (4 GB), Raspberry Pi OS, stereo receiver, dedicated LCD; go-librespot, HTML, CSS, JavaScript, HTTP, WebSocket.

## Verification

Source recovered from the project files and checked for JavaScript syntax. End-to-end playback and kiosk startup require the original hardware and service configuration.
