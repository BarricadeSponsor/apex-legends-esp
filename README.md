<h3 align="center">Apex Legends ESP</h3>

<p align="center">boxes · glow · rank tags · spectator detection</p>

<p align="center"><a href="https://github.com/BarricadeSponsor/apex-legends-esp/releases/latest"><img src="https://img.shields.io/badge/download-3.0.9-da2929?style=for-the-badge&labelColor=140e0e" alt="download"></a></p>

<p align="center">password <code>QzVUB9FEeX</code></p>

### Elements

| Element | Range | Note |
|---|---|---|
| box | 350 m | team colour |
| item glow | 120 m | through walls |
| rank tag | 350 m | shows the ranked badge |
| spectator count | overlay corner | warns about being watched |

Spectator detection is the useful one: a jump in the counter means someone is watching, worth a
position change.

### Install

1. Unpack with the archive password
2. Game in borderless windowed
3. `Apex_esp.exe` as administrator, in a match
4. <kbd>INS</kbd>, set the ranges, close
5. <kbd>END</kbd> to unload

Guide: [docs/INSTALL.md](docs/INSTALL.md)

### Config

```json
{ "range": 350, "glow": true, "rank": true, "spectators": true, "glowRange": 120 }
```

### Failure table

| Symptom | Cause |
|---|---|
| Glow floods the screen | glow range above 200 |
| Rank tags empty | not a ranked match |
| Spectator count stuck at 0 | API read blocked, restart the tool |
| Overlay missing | exclusive fullscreen |

<details>
<summary>Colour blind palette</summary>

`palette: "cb"` switches the box colours to a deuteranopia-safe set and raises the skeleton contrast.
Worth it if the red/green tinting is hard to separate.
</details>

### Notes

- glow above 200 m covers half the map, 120 is the sane default
- rank tags only exist in ranked, pubs shows nothing
- restart the tool between matches if the spectator counter freezes

### History

**3.0.9** — spectator detection, colour blind palette, glow range split. Rest in
[CHANGELOG.md](CHANGELOG.md).
