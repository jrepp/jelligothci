# Jelligotchi

A small virtual pet for the **Waveshare ESP32-S3-Touch-AMOLED-1.75 (SKU 31261)**
and the 1.75C, with a native SDL desktop version. Both run the same C11 game and renderer.

Care for four pets: the unicorn, who greets new players, Nirmal the ninja, and two jellies (Mint, who grows into Lilac).
Feed, play, and share healthy routines and everyday moments.
Collect nine keepsakes and gift them to another pet. Sleep can track your own
bedtime and wake-up alongside the pet, with a rolling sleep score and a short
journal. This is a playable prototype; balance and artwork are still evolving.

## Download

Get the latest macOS or Windows build from
[GitHub Releases](https://github.com/jrepp/jelligothci/releases).
Native ZIPs include the game, authored PNGs, asset manifest, standalone preview,
and live-art tooling. SDL is bundled. Separate source-art and source-code archives
are also published. See [release details](docs/releases.md) for platform limits.

## Run locally

You need a C compiler, CMake 3.21+, Ninja, Make, and SDL2 2.0.18+.
On macOS, install Xcode command-line tools, then:

```sh
brew install cmake ninja sdl2
make run           # build, play, and save to build/pet-save.0 / .1
make run-live      # same game, with authored PNG hot reload
```

First builds download the pinned local Python/asset tools. Nothing changes your
shell profile. [CONTRIBUTING.md](CONTRIBUTING.md) covers other platforms and setup.

Tap MENU or swipe up to open the ring. Swipe down goes back or closes it;
swipe sideways on the main scene changes the visible stat. Settings holds pet
selection, sleep/wake, the clock, the battery indicator toggle, and the sound
level (0–10, default 5). Space pauses; Escape quits. After three minutes without
input the screen turns off while the pet keeps living; double tap (double-click on
the desktop) to wake it.

The executable starts an unsaved session unless given `--save BASE`. `make run`
enables saves. See [playing and persistence](docs/playing.md) for sleep, habits,
collections, and offline progress.

## Debug CLI

`make run` opens a local debug socket. In another terminal:

```sh
./scripts/jelli-viewer --socket build/jelli-debug.sock
./scripts/jelli-debug --socket build/jelli-debug.sock state
./scripts/jelli-debug --socket build/jelli-debug.sock habits
```

The viewer is a readable event stream with game controls, cheats, clock sync,
and sleep history. The same protocol works over the ESP32 USB port. Details:
[debug commands and tunables](docs/playing.md#debug-cli).

## Art workflow

Edit PNGs under `assets/slice/` while `make run-live` runs. Valid edits refresh
without restarting the pet; bad or incomplete files retain the last valid art.
Bounds, centroids, and creature ground anchors update with the image.

```sh
./scripts/uv run --python 3.12 tools/assets/build_slice.py
open build/assets/preview.html    # macOS; otherwise open in your browser
```

The preview includes all 102 assets, including the eight ninja and eight unicorn poses, nine distinct presents, and seven battery icons; 95 of them are high-resolution art.
[Art inventory](assets/slice/README.md) · [live authoring guide](docs/artwork.md)

## Hardware bring-up

```sh
make esp-bootstrap
make esp-build
./scripts/esp ports
make esp-flash PORT=<discovered-port>
```

For the 1.75C, prefix each command with `JELLI_ESP_BOARD=1.75c`.
Use the repository-local SDK and discover the port each time. A successful build
or serial startup does not verify physical display, touch, or audio behavior.
[Hardware guide](docs/hardware.md) covers flashing, monitoring, and current limits.

The board can also hold Loki Agent, the voice agent app ([RFC-003](docs-cms/rfcs/rfc-003-voice-agent-companion.md)),
beside the pet ([ADR-013](docs-cms/adr/adr-013-two-apps-on-one-board-with-flash-layout-a.md)).
After flashing the pet once with layout A:

```sh
make esp-agent-flash PORT=<discovered-port>          # boot choice back to the pet, then writes ota_0
./scripts/jelli-debug --port <discovered-port> app agent   # pet saves, then restarts into the agent
./scripts/loki-agent --port <discovered-port> probe chip
./scripts/loki-agent --port <discovered-port> boot pet
```

[Two apps on one board](docs/hardware.md#two-apps-on-one-board) has the details. The
board and Loki Bridge on the Mac talk [`loki/1`](docs/loki-protocol.md); the bridge
is a Swift package in `bridge/`.

## Development

```sh
make test          # shared core + desktop integration
make core-test     # no SDL dependency
make sanitize      # address / undefined-behavior checks
make hooks-check   # formatting, analysis, size limits, docs
make bridge-test   # Loki Bridge's Swift tests (macOS 26 or later)
```

The portable core uses injected time and caller-owned memory. SDL and ESP32 own
their run loops, input, and display buffers. See the
[architecture contracts](docs/development.md#boundary-between-engine-and-host)
before changing interfaces; follow [CONTRIBUTING.md](CONTRIBUTING.md).

## Documentation

| Topic | Guide |
| --- | --- |
| Gameplay, saves, sleep, event console, CLI, tunables | [Playing and debugging](docs/playing.md) |
| PNG editing, hot reload, preview and asset validation | [Artwork](docs/artwork.md) and [source inventory](assets/slice/README.md) |
| Core/host contracts, checks, tool pins and CI | [Development](docs/development.md) |
| ESP32 setup, build, flash and device verification | [Hardware](docs/hardware.md) |
| Native ZIPs, release workflow and versioning | [Releases](docs/releases.md) |
| Contributor setup and validation | [CONTRIBUTING.md](CONTRIBUTING.md) |
| Repository access, recovery and maintainer handoff | [Maintainer guide](docs-cms/memos/memo-005-contributor-and-maintainer-handoff.md) |
| Latest slice changes and verification status | [Sleep, habits and collectibles](docs-cms/memos/memo-018-sleep-habits-and-collectible-presents.md) |
| Decisions, requirements and proposals | [Project memory index](docs-cms/README.md) |
| Planned game systems | [RFC-001](docs-cms/rfcs/rfc-001-virtual-pet-systems-architecture.md) and [pet memory proposal](docs-cms/rfcs/rfc-002-pet-memory-and-persistent-activities.md) |

## Brave search on the Mac bridge

The bridge owns the MCP session. Concurrent requests share initialization
and follow the negotiated version and session ID. The client checks reply
IDs and clears stale session state on expiry. Run MCPClientTests from the
bridge package when changing this behavior. The board protocol is unchanged.
