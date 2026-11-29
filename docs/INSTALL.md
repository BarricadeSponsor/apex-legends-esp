# Install

## Need

- Windows 10 22H2 / 11 x64
- borderless windowed
- administrator rights

## Steps

1. Unpack with the README password
2. Game in borderless windowed, enter a match
3. `Apex_esp.exe` as administrator
4. <kbd>INS</kbd>, set the ranges, close the menu
5. <kbd>END</kbd> unloads

## Config

`config\esp.json`

```json
{ "range": 350, "glow": true, "rank": true, "spectators": true, "glowRange": 120, "palette": "default" }
```

`palette` accepts `default` or `cb` for the colour blind variant.

## Ranges

Box and rank at 350 m, glow at 120 m. Over 200 m of glow turns the screen into soup — the range is
separate for that reason.

## Problems

- Glow unreadable: lower `glowRange`
- No rank tags: pubs match, ranked only
- Spectator counter frozen: restart the tool
- Nothing drawn: exclusive fullscreen
