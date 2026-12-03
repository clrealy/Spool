# romcom

Turns a ROM you own into **one playable `.html` file**. 

```
romcom game.sfc        # -> game.html, open it in a browser and play
```

The ROM gets packed into the page as base64, and [EmulatorJS](https://emulatorjs.org) (RetroArch cores compiled to WebAssembly) runs it. No server, no install, just one file.

## Install

```
curl -LO https://raw.githubusercontent.com/clrealy/romcom/main/romcom
chmod +x romcom && mv romcom ~/.local/bin/
```

Only needs `python3`, nothing else.

## Usage

```
romcom game.gba                  # -> game.html next to the ROM
romcom game.gba -o out.html      # pick the output name
romcom weird.bin --core segaMD   # force a system
romcom game.z64 --title "OoT"    # set the page title
romcom --list                    # list supported systems
```

## SVG output

romcom can also spit out an `.svg` with the game inside.

```
romcom game.gba --svg                 # -> game.svg
romcom game.gba -o game.svg           # same thing, the .svg extension is enough
romcom game.gba --svg --size 640x480  # fixed size instead of filling the window
romcom --wrap page.html               # wrap ANY html page into page.svg, no ROM needed
```

The whole romcom page goes into an `<iframe srcdoc>` inside the SVG's `<foreignObject>`, so it runs exactly like the HTML version. `--wrap` works on old romcom `.html` files or any other self-contained page.

Catch: it only runs when you **open the .svg directly in a browser tab**. Used as an `<img>`, a CSS background, or uploaded somewhere that sanitizes SVGs (most sites do), the scripts get stripped and you just see a black box.

The system comes from the file extension. If the extension is missing or wrong, romcom reads the ROM header to figure it out (NES, N64, GB/GBC, GBA, Genesis).

## Supported systems

NES, SNES, Game Boy, Game Boy Color, Game Boy Advance, Nintendo 64, Nintendo DS, Genesis / Mega Drive, Master System, Game Gear, 32X, PC Engine / TurboGrafx, Atari 2600, Atari 7800, Atari Lynx, WonderSwan, Neo Geo Pocket, Virtual Boy, ColecoVision.

Disc-based systems (PS1, GameCube, etc.) aren't supported. Their images are way too big for one HTML file, and most of them need BIOS files.

## Notes

- **First open needs internet.** The emulator core loads from `cdn.emulatorjs.org`. The ROM itself is already in the file.
- **Controls:** keyboard and gamepads both work. Use the controls button in the emulator's bottom bar to remap.
- **Saves:** in-game saves and save states are stored in your browser, so clearing site data wipes them.
- **Big ROMs = big files.** Base64 adds about a third, so a 32 MB N64 ROM turns into a ~43 MB HTML file.
- Unzip ROMs first. romcom wants the raw file.

## Legal

romcom doesn't come with any games. Only use ROMs you dumped from carts you own, and keep the HTML files it makes to yourself. A page with a commercial ROM inside is still that ROM, so don't host or share them.

## License

MIT. EmulatorJS is GPL-3.0 and gets loaded from its CDN at runtime, so it isn't bundled in this repo.
