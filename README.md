# spool

Pack ROMs you own into `.spl` files and play them in **SpoolLoader**, one HTML page with the emulator built in. Works offline.

```
spool pack game.sfc       # -> game.spl
spool loader              # -> SpoolLoader.html, open it and drop .spl files in
spool html game.sfc       # -> game.html, one game in one page (what romcom used to do)
```

spool used to be **romcom**. The `romcom` command still works as an alias.

## Install

```
gurt install spool
```

or by hand: put `spool` and `loader-template.html` in the same folder (e.g. `~/.local/bin/`) and `chmod +x spool`. Only needs `python3`.

## Commands

```
spool pack game.gba [-o x.spl] [--title "Name"] [--core segaMD]
spool info game.spl                  # what's inside
spool unpack game.spl                # get the original ROM back (sha1 checked)
spool loader [--cores snes,gba,n64]  # build SpoolLoader.html (default: every system)
spool html game.gba [--svg] [--size 640x480]   # one game, one page (.html or .svg)
spool wrap page.html [--size 640x480]          # wrap any HTML page in an .svg
spool gui [roms...]                  # converter app (needs python3-tk / tk)
spool --list                         # supported systems
```

`romcom game.sfc` is the same as `spool html game.sfc`, and `romcom --wrap page.html` is the same as `spool wrap page.html`.

## Converter app

`spool gui` opens Spool Converter: add ROMs, pick `.spl` / `.html` / `.svg`, hit Convert. Batch converts, auto-detects the system (or pick one), and has a tab that builds SpoolLoader with the systems you tick. Needs Tk (`python3-tk` on Debian/Ubuntu/Fedora, `tk` on Arch).

## SpoolLoader

- Drop in a `.spl` and it starts right away. Spools you add stay in a library on the page (in your browser's IndexedDB, never uploaded).
- EmulatorJS 4.2.3 and the cores are inside the HTML, so nothing loads from the internet. A full loader is about 23 MB. `--cores` makes a smaller one, and systems that aren't built in get their core from the EmulatorJS CDN.
- SpoolLoader has no games inside, so it's fine to share. `.spl` files and `spool html` pages do have the game inside, so keep those to yourself.

## File type

`spool-mime.xml` makes file managers call `.spl` files **Spool ROM** (`application/x-spool`). GURT installs it for you. By hand: `xdg-mime install --novendor spool-mime.xml`.

## .spl format (v1)

| bytes | what |
|---|---|
| 6 | magic `SPOOL\x01` |
| 4 | header length, little-endian uint32 |
| N | header, UTF-8 JSON: `v`, `name`, `core`, `file`, `size`, `sha1`, `z` |
| rest | the ROM, zlib-compressed (`z: "deflate"`) or raw (`z: "none"`) |

## Supported systems

NES, SNES, Game Boy / Color, Game Boy Advance, Nintendo 64, Nintendo DS, Genesis / Mega Drive, Master System, Game Gear, 32X, PC Engine / TurboGrafx, Atari 2600, Atari 7800, Atari Lynx, WonderSwan, Neo Geo Pocket, Virtual Boy, ColecoVision.

Disc-based systems (PS1, GameCube, etc.) aren't supported.

## Notes

- It's still emulation (EmulatorJS / RetroArch cores in WebAssembly), it just doesn't show the emulator.
- Keyboard and gamepads both work. Remap with the controls button in the bottom bar.
- Saves and save states are stored in your browser.
- SVG output only runs when the `.svg` is opened directly in a browser tab. As an `<img>` or after a sanitized upload, scripts never run.

## Legal

spool doesn't come with any games. Only use ROMs you dumped from carts you own.

## License

MIT. EmulatorJS is GPL-3.0. `spool loader` downloads it from npm and builds it into the HTML it makes, so a SpoolLoader you share carries GPL-3.0 code (source: https://github.com/EmulatorJS/EmulatorJS).
