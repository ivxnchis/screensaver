# Drift — Screensaver

A calm, animated clock screensaver: https://screensaver-wine-kappa.vercel.app

Every look can be set from the URL, so a screensaver app that can't open settings
can still start with the look you want. Paste the link and it stays.

## Presets

| Link | Look |
| --- | --- |
| `#1` | **Drift**: flowing particles, Dusk colors, serif clock |
| `#2` | **Starlight**: drifting stars, Glacier colors, thin sans |
| `#3` | **Northern**: aurora, Moss colors, grotesk |
| `#4` | **Ember**: waves, Ember colors, display serif |
| `#5` | **Bloom**: soft glow, Bloom colors, rounded, tinted clock |
| `#6` | **Terminal**: flow, Noir colors, mono with seconds |
| `#7` | **Minimal**: plain dark background, condensed, no date (good for OLED) |
| `#8` | **Arcade**: waves, Citrus colors, pixel font with seconds |
| `#9` | **Bedside**: dark red, 12-hour, dimmed 40% |

Example: `https://screensaver-wine-kappa.vercel.app/#4`

Presets also work by name (`#bedside`), and you can add settings on top of one:
`#9&dim=60`.

## Building your own

Open `https://screensaver-wine-kappa.vercel.app/#setup` (or press **S**), pick
everything in the Customize panel and copy the link at the bottom. Or write it by hand:

```
https://screensaver-wine-kappa.vercel.app/#bg=stars&palette=sakura&font=script&pos=bottom-left
```

| Setting | Values | Default |
| --- | --- | --- |
| `bg` | `flow` `aurora` `glow` `stars` `waves` `solid` | `flow` |
| `palette` | `dusk` `tide` `ember` `moss` `bloom` `sakura` `glacier` `citrus` `noir` `night` | `dusk` |
| `font` | `serif` `sans` `grotesk` `rounded` `display` `condensed` `mono` `pixel` `script` | `serif` |
| `clock` | `24` `12` `off` | `24` |
| `seconds` | `1` / `0` | `0` |
| `date` | `1` / `0` | `1` |
| `size` | `s` `m` `l` `xl` | `l` |
| `pos` | `center` `top` `bottom` `top-left` `top-right` `bottom-left` `bottom-right` | `center` |
| `ink` | `white` `tint` (clock takes the palette's color) | `white` |
| `dim` | `0`–`90` (percent darker) | `0` |
| `cycle` | `1` to rotate colors every 2 minutes | `0` |

If your app drops the `#` part of links, the same settings work as a query string:
`/?bg=aurora&palette=tide`.

## Keyboard

`S` customize · `1`–`9` presets · `Space` / `←` `→` colors · `B` background ·
`T` font · `C` show/hide clock · `H` 12/24 hour · `D` date · `F` or double-click fullscreen

Any change you make with the keyboard or panel also updates the address bar, so
the current URL is always a link to the current look.
