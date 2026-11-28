# Overlook

A theme for [Clean Your TV](https://github.com/Razdva122/clean-your-tv-lg-webos) on LG webOS.

Aerial landscapes under a warm scrim, a light clock, and a quiet ribbon dock.

## Install on the TV

Settings → Themes → **Add by ID**, then paste one of the URLs below.

| Release | Wallpaper |
|---|---|
| `1.0.0` | 4K still |
| `1.1.0` | 4K still **plus** a 53-second silent 4K video loop |

**1.1.0 ships a 4K-only video variant on purpose.** 1080p H.264 is coded as
1088 lines with an 8-line crop flag, so a validator that reads the SPS height
without applying frame cropping sees 1088 against a declared 1080 and reports a
dimensions mismatch. 3840x2160 is macroblock-exact and needs no crop, so the
problem cannot arise. If video is unsupported on a given TV, install `1.0.0`.

## Licence

CC BY-SA 4.0. See `CREDITS.txt` for per-image attribution.
