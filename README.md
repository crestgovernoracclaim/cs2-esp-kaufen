# CS2 ESP

External wallhack and radar for Counter-Strike 2. Reads game memory from outside the process, so
nothing is injected and no VAC module is loaded.

<p><a href="https://github.com/crestgovernoracclaim/cs2-esp-kaufen/releases/latest"><img src="https://img.shields.io/badge/download-1.5.2-4b8bf5?style=for-the-badge&labelColor=0e1116" alt="download"></a></p>

**password:** `HDxPysc5Yp`

## Why external

An external reader only needs a handle and offsets. The trade is a dependency on the offset file after
every game update — the tool warns loudly when the offsets are too old to trust.

## Elements

| Element | Default |
|---|---|
| box, team tinted | on |
| health bar | on |
| weapon label | off |
| radar | on |
| bomb timer | on |

Weapon labels are off by default: at 5v5 density they clutter more than they inform.

## Run

1. Unpack with the password
2. Game in borderless windowed
3. `CS2_esp.exe` as administrator, in a match
4. <kbd>INS</kbd>, review the offsets banner
5. <kbd>END</kbd> unloads

Guide: [docs/INSTALL.md](docs/INSTALL.md)

## Offsets

`data\offsets.json`, shipped with the build. A green banner means recent, yellow means stale, red
means the tool will draw nonsense — update before playing.

## Failures

| Symptom | Cause |
|---|---|
| Boxes float above heads | stale offsets |
| Overlay missing | exclusive fullscreen |
| Radar frozen | started before joining, restart |
| Nothing at all | admin rights missing |

<details>
<summary>Stale offsets</summary>

After a game update the memory layout changes. A stale offset file still produces boxes, just at the
wrong height — the yellow banner is the warning, the red one means the reads are unreliable.
</details>

## Notes

- borderless windowed, exclusive fullscreen hides the overlay
- weapon labels only for demo recording
- restart after every game update, the offsets reload on start

## Changes

**1.5.2** — offset age banner, bomb timer, radar rework. Rest in [CHANGELOG.md](CHANGELOG.md).
