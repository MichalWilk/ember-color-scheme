# Ember

A warm dark color scheme inspired by [Gruvbox](https://github.com/morhetz/gruvbox), built around an amber primary accent. Designed for terminals, editors and tiling window managers.

**[Live preview](https://michalwilk.github.io/ember-color-scheme/)**

## Palette

### Backgrounds

| Name | HEX | RGB | Role |
|---|---|---|---|
| `bg_hard` | `#1a1918` | `26, 25, 24` | Base background |
| `bg0` | `#242220` | `36, 34, 32` | Elevated surfaces |
| `bg1` | `#2e2c2a` | `46, 44, 42` | UI surfaces |
| `bg2` | `#3e3c3a` | `62, 60, 58` | Borders |
| `bg3` | `#524f4d` | `82, 79, 77` | Inactive |
| `bg4` | `#6a6765` | `106, 103, 101` | Disabled |
| `bg_statusline` | `#141312` | `20, 19, 18` | Statusline |
| `bg_selected` | `#362510` | `54, 37, 16` | Selection |

### Foreground

| Name | HEX | RGB | Role |
|---|---|---|---|
| `fg_dim` | `#9a9491` | `154, 148, 145` | Muted text |
| `fg` | `#e8e4dd` | `232, 228, 221` | Primary text |
| `fg_bright` | `#ffffff` | `255, 255, 255` | Emphasized |

### Accents

| Name | HEX | RGB | Role |
|---|---|---|---|
| `orange` | `#fe8019` | `254, 128, 25` | Primary accent |
| `red` | `#e85045` | `232, 80, 69` | Errors |
| `green` | `#85b829` | `133, 184, 41` | Success |
| `yellow` | `#f0be38` | `240, 190, 56` | Warnings |
| `blue` | `#5296c8` | `82, 150, 200` | Info |
| `purple` | `#a87ac0` | `168, 122, 192` | Git branches |
| `cyan` | `#5eb8a8` | `94, 184, 168` | Secondary |

### Glass surfaces

Frosted glass variants based on `bg0` for transparent terminals and compositors.

| Name | Base | Opacity | Blur | Role |
|---|---|---|---|---|
| `glass_thick` | `bg0` | 82% | 20px | Terminal background, editor panels |
| `glass_regular` | `bg0` | 64% | 20px | Floating windows, scratchpads |
| `glass_thin` | `bg0` | 45% | 20px | Notifications, status overlays |

#### Terminal config examples

```ini
# kitty
background #242220
background_opacity 0.82
background_blur 20
```

```toml
# alacritty
[window]
opacity = 0.82

[colors.primary]
background = "#242220"
```

```ini
# wezterm
config.window_background_opacity = 0.82
config.macos_window_background_blur = 20
```

#### Compositor rules

```conf
# hyprland
windowrulev2 = opacity 0.82 0.75, class:^(kitty)$
decoration {
    blur {
        enabled = true
        size = 8
        passes = 2
    }
}
```

```conf
# sway
for_window [app_id="kitty"] opacity 0.82
```

## Usage

Open `index.html` in a browser. Click any swatch to copy its HEX value, `Ctrl+Click` copies as `rgba()`. The "Copy full palette" button exports all tokens including glass surfaces.

## Credits

Inspired by [Gruvbox](https://github.com/morhetz/gruvbox) by Pavel Pertsev (morhetz).

## License

[MIT](LICENSE)
