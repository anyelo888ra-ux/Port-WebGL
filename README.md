# Port-WebGL

A browser-based catalog for independently maintained game-port and emulation projects.

## Current catalog
- **Super Mario 64** — opens the existing NEXUS-SM64 iframe experience (N64Wasm).
- **Luigi's Mansion** — GameCube project page; emulator integration is pending.
- **Luigi's Mansion 2** — Nintendo 3DS project page; emulator integration is pending.

## Project structure
- `index.html`: game catalog.
- `data/games.json`: catalog manifest.
- `assets/logo/`: original Port-WebGL identity artwork.
- `assets/games/`: original SVG banners made for the catalog.
- `games/`: individual game pages.
- `docs/`: contributor and integration documentation.
- `legal/`: legal and content policy.
- `favicon.svg`: browser tab icon.

## Development
Open the project through a local static server or deploy the repository to Vercel. No build command or framework preset is required.

## ROM and legal notice
Port-WebGL does not provide, host, or download commercial ROMs, BIOS files, game assets, or copyrighted manuals. A game page may provide a local file picker for user-supplied files, but selecting a file does not guarantee that the browser has a compatible emulator core. Users are responsible for ensuring they have the rights to use their files under applicable law.

The MIT license applies only to original Port-WebGL code and original project artwork, not third-party games, trademarks, emulator projects, or game assets.
