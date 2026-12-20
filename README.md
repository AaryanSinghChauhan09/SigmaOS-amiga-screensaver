# SigmaOS amiga-screensaver

> Forked from AaryanSinghChauhan09/SigmaOS-amiga-screensaver (MIT). See `SIGMAOS_FORK.md`.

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

## See Also

Related SigmaOS **sigmaos** repositories:

- [SigmaOS-aether](https://github.com/AaryanSinghChauhan09/SigmaOS-aether) — SigmaOS-aether
- [SigmaOS-aether.nvim](https://github.com/AaryanSinghChauhan09/SigmaOS-aether.nvim) — SigmaOS-aether.nvim
- [SigmaOS-app-env](https://github.com/AaryanSinghChauhan09/SigmaOS-app-env) — SigmaOS-app-env
- [SigmaOS-archs](https://github.com/AaryanSinghChauhan09/SigmaOS-archs) — SigmaOS-archs
- [SigmaOS-audio-tuner](https://github.com/AaryanSinghChauhan09/SigmaOS-audio-tuner) — SigmaOS-audio-tuner
