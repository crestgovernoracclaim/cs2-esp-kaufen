# Install

## Need

- Windows 10 22H2 / 11 x64
- borderless windowed
- administrator rights

## Steps

1. Unpack with the README password
2. Check the offsets banner colour on start — green only
3. Game in borderless windowed, in a match
4. `CS2_esp.exe` as administrator
5. <kbd>INS</kbd>, set the elements, close
6. <kbd>END</kbd> unloads

## Config

`config\esp.json`

```json
{ "box": true, "health": true, "weapon": false, "radar": true, "bomb": true, "range": 300 }
```

## Offsets

`data\offsets.json` ships with the build. Green banner recent, yellow stale, red unreliable. After a
game update, replace the file before playing.

## Problems

- Boxes too high or too low: stale offsets
- Overlay hidden: exclusive fullscreen
- Radar frozen: start after joining
- No draw: run as administrator
