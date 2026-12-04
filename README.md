# spool

Pack ROMs and PS1 discs you own into `.spl` files (xz-compressed) and play them in **SpoolLoader**, one HTML page with the emulator built in. Works offline.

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
spool pack game.gba [-o x.spl] [--title "Name"] [--core segaMD] [--compress xz|deflate|none]
spool pack game.cue                  # PS1: the .cue + every .bin it lists, one .spl
spool pack game.chd                  # PS1 as one CHD (smallest)
spool pack game.zip                  # zipped ROMs and discs work, spool finds the game inside
spool pack game.7z                   # .7z / .rar too (needs 7-Zip: p7zip-full / p7zip / 7zip)
spool info game.spl                  # what's inside
spool unpack game.spl                # get the original ROM back (sha1 checked)
spool loader [--cores snes,gba,n64]  # build SpoolLoader.html (default: every system)
spool html game.gba [--svg] [--size 640x480]   # one game, one page (.html or .svg)
spool wrap page.html [--size 640x480]          # wrap any HTML page in an .svg
spool bundle MyGame/ [-o game.html] [--svg]    # a whole HTML5 game folder (or .zip/.7z) -> one .html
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

## HTML5 games: spool bundle

`spool bundle MyGame/` packs a whole HTML5 game (a folder with an `index.html`, like what the itch.io app downloads, or a `.zip`/`.7z` of it) into **one .html file** that plays offline.

- Every file of the game goes inside the page (xz'd). The game runs in a frame with a small shim, so its `fetch`, XHR, images, sounds, scripts, CSS, fonts and Web Workers load from inside the file.
- Libraries the game loads off the internet (jQuery from a CDN, etc.) get downloaded into the bundle, so they work offline too. Trackers and ads are skipped. `--no-download` turns that off.
- Tested with 2048, Hextris and A Dark Room (sounds and all), fully offline.
- Won't work: games that need a server (online multiplayer), and engines that need special browser headers (Godot 4 with threads). Unity builds made with gzip/brotli compression and no "decompression fallback" won't load either.
- `--svg` makes an .svg instead, like `spool html --svg`.

## Saves, backups and updates

- In-game saves and save states stay in your browser (IndexedDB), and each game keeps its own controls and settings.
- **Back up library + saves** downloads one `.spoolbak` file with your spools, saves, save states and emulator settings. Open a new SpoolLoader, hit **Restore a backup** (or drop the `.spoolbak` on it), and it's all there. That's how you move to a new version, browser or computer.
- **Update check (Google Drive):** if you share SpoolLoader from Drive, build it with
  `spool loader --drive "https://drive.google.com/file/d/…/view" --drive-key YOUR_KEY`
  (or fill in the Drive fields in `spool gui`). When the Drive file changes, SpoolLoader shows a "new SpoolLoader is out" banner that links to it. To update the file without changing the link: Drive → right-click → File information → Manage versions → Upload new version.
- The key: Google Cloud console → new project → enable the **Google Drive API** → Credentials → Create API key, then restrict it to the Drive API. It only reads public info about files shared with "anyone with the link".

## .spl format (v1)

| bytes | what |
|---|---|
| 6 | magic `SPOOL\x01` |
| 4 | header length, little-endian uint32 |
| N | header, UTF-8 JSON: `v`, `name`, `core`, `file`, `size`, `sha1`, `z` |
| rest | the payload, compressed per `z`: `xz` (default), `deflate` or `none`. The payload is the ROM, or for a multi-file disc an uncompressed zip of its files (`file` ends in `.zip`, `files` lists them) |

## PlayStation

- Works with `.chd`, `.cue` + `.bin`, `.pbp`, `.m3u` (multi-disc), `.ccd`/`.img` and `.iso`. Point spool at the `.cue` (or one of its `.bin`s) and every file of the disc goes into the `.spl`.
- **CHD is the best**: one file, already compressed (spool stores it as-is, xz can't shrink it). `chdman createcd -i game.cue -o game.chd` makes one.
- No BIOS needed. PCSX-ReARMed has a built-in HLE BIOS, but some games want a real one.
- PS1 discs are big (up to ~700 MB), so use a `.spl` + SpoolLoader for them. A single-page `spool html` of a whole disc will be too much for most browsers.

## Compression

`.spl` files are xz-compressed by default (OoT: 32 MB → 21.9 MB, deflate gets 25.3 MB). xz is slower to pack (~16 s for 32 MB), so `--compress deflate` is there if you want it fast. Files that are already compressed (CHD, PBP) are stored as-is. SpoolLoader reads all three, and old deflate spools still work.

## Supported systems

NES, SNES, Game Boy / Color, Game Boy Advance, Nintendo 64, Nintendo DS, Genesis / Mega Drive, Master System, Game Gear, 32X, PC Engine / TurboGrafx, Atari 2600, Atari 7800, Atari Lynx, WonderSwan, Neo Geo Pocket, Virtual Boy, ColecoVision, PlayStation.

Other disc systems (PS2, GameCube, Saturn, etc.) aren't supported. EmulatorJS has no PS2 core.

## Notes

- It's still emulation (EmulatorJS / RetroArch cores in WebAssembly), it just doesn't show the emulator.
- Keyboard and gamepads both work. Remap with the controls button in the bottom bar.
- Saves and save states are stored in your browser.
- SVG output only runs when the `.svg` is opened directly in a browser tab. As an `<img>` or after a sanitized upload, scripts never run.

## Legal

spool doesn't come with any games. Only use ROMs you dumped from carts you own.

## License

MIT. SpoolLoader includes xzwasm (MIT, Steve Sanderson) with xz-embedded (public domain) to read xz spools. EmulatorJS is GPL-3.0. `spool loader` downloads it from npm and builds it into the HTML it makes, so a SpoolLoader you share carries GPL-3.0 code (source: https://github.com/EmulatorJS/EmulatorJS).
