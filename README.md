# SigmaOS amiga-screensaver

The demos SigmaOS plays when Amiga Demos is chosen as the screensaver, in Appearance > Branding > Screensaver. They are packaged as `sigmaos-amiga-screensaver`, which installs them under `/usr/share/sigmaos-amiga-screensaver/demos` and pulls in FS-UAE to play them.

Each demo is a directory holding the original disk images under `media/`, an FS-UAE configuration and a saved state under `variants/`, and a `config.json` naming them. The saved state is taken once the demo is playing, so the screensaver starts mid-demo with no disk loading. Every configuration uses FS-UAE's built-in AROS Kickstart, so no Commodore ROM is needed.

The selection, configurations and saved states are the work of [Andrés Villagrán](https://github.com/avillagran), from his [sigmaos-amiga](https://github.com/avillagran/sigmaos-amiga) project. The demos belong to the groups that made them, and are included as the scene released them.

| Demo | Group |
|---|---|
| 242 | Fairlight & Virtual Dreams |
| All Around | Fairlight |
| AMIGARAVE | Desire |
| Dandelion | The Electronic Knights |
| Day of Reckoning | Digital |
| Digital Complexity | Crass |
| Disney's Trackmo | Faculty |
| Dragon | animators |
| elevation | The Electronic Knights |
| Faster Than Hell | World Federation of Mad Hackers |
| Gammelheter 2 | Senex |
| Genesis - The Beginning | Paradise |
| Hello Amiga! | Mercury |
| hydra | Investation |
| Impressions | AMIGALS |
| Internal Exile | Infocorner |
| iraq | animators |
| megademo 8 | Kefrens |
| Megademo | The Giants |
| Megademo | The Silents |
| Move Any Mountain | Lazy Bones |
| Nofflight | Piston |
| State of the Art | Spaceballs |
| The Killing Joke | Batman Group |
| The Melted Experience | The Electric Touch |
| Time Zone | Tristar & Red Sector Inc. |
| Total destruction | Crionics |
| Unknown Territory | Axis |
| Vectorize | Red Sector Inc. |
| Virtual World | TomSoft |
| Wildcat | DMA |
## Documentation

Wiki documentation is available in the SigmaOS Wiki Staging repository:

- [SigmaOS Wiki Staging](https://github.com/AaryanSinghChauhan09/sigmaos-wiki-staging#SigmaOS-amiga-screensaver) - Full Wiki documentation for all SigmaOS components

## What's next

- Harden edge cases, extend differential tests against the reference behavior, and wire the component into the ISO image / dependent suites.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

## See Also

Related SigmaOS **sigmaos** repositories:

- [SigmaOS-aether](https://github.com/AaryanSinghChauhan09/SigmaOS-aether) — Aether - visual theming app: wallpaper color extraction (median-cut palette) applied as desktop-wide themes (Wails)
- [SigmaOS-aether.nvim](https://github.com/AaryanSinghChauhan09/SigmaOS-aether.nvim) — Neovim aether plugin for SigmaOS
- [SigmaOS-app-env](https://github.com/AaryanSinghChauhan09/SigmaOS-app-env) — Application runtime environment manager — sandboxed app profiles (env vars, filesystem mounts, network access, resource hints) that generate launch commands
- [SigmaOS-arch](https://github.com/AaryanSinghChauhan09/SigmaOS-arch) — arch(1)-compatible machine hardware name printer
- [SigmaOS-audio-tuner](https://github.com/AaryanSinghChauhan09/SigmaOS-audio-tuner) — Audio control for SigmaOS — pactl/wpctl-style CLI over PipeWire/PulseAudio: sink/source listing, volume, mute, default-device routing, server info