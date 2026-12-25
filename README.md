# Omarchy Bondrewd Theme

**A dark, violet-and-ash theme for [Omarchy](https://omarchy.org) inspired by Bondrewd from _Made in Abyss_.**

Deep near-black surfaces, crisp white text, and muted purple accents echo the glow of Bondrewd's visor. The theme ships a complete Omarchy palette, four high-resolution character wallpapers, an Alacritty color config, and a desktop preview.

![Bondrewd theme preview](preview.png)

## Highlights

- **Dark mode** with a near-black violet background (`#05010B`) and a muted purple accent (`#8d6dac`)
- **Full Omarchy palette** in `colors.toml` — terminals, Hyprland borders, the Omarchy shell, btop, Neovim, VS Code, keyboard backlight, and other themed apps pick up matching colors automatically
- **Four Bondrewd wallpapers** with a mix of painterly, ink, cinematic, and minimalist styles
- **Standalone Alacritty color scheme** included as `alacritty.toml`
- **Preview screenshot** matching the first wallpaper

## Requirements

- [Omarchy](https://omarchy.org) v4 (the palette was generated for Omarchy v4)
- `git`, for either installation method

This is a color theme only. It does not install fonts, icon sets, shell plugins, or Hyprland keybindings.

## Installation

### Recommended: Omarchy CLI

```bash
omarchy theme install https://github.com/cristian-corbalan/omarchy-bondrewd-theme.git
```

This clones the theme to `~/.config/omarchy/themes/bondrewd` and applies it automatically. The repository name maps to the theme name **Bondrewd**.

If the theme is already installed and you just want to re-apply it:

```bash
omarchy theme set bondrewd
```

> **Note:** Omarchy treats themes installed from a git repository as untrusted for executable configs. During `omarchy theme install`, `alacritty.toml` is not used as-is; Omarchy regenerates terminal colors from `colors.toml` instead. The bundled `alacritty.toml` matches the palette and is useful for manual setups.

### Manual installation

```bash
git clone https://github.com/cristian-corbalan/omarchy-bondrewd-theme.git \
  ~/.config/omarchy/themes/bondrewd
omarchy theme set bondrewd
```

Make sure `~/.config/omarchy/themes/bondrewd` does not already exist before cloning.

## Wallpapers

All wallpapers live in [`backgrounds/`](backgrounds/) and are displayed in 16:9 landscape orientation.

| Wallpaper                                                                        | Resolution      |
| -------------------------------------------------------------------------------- | --------------- |
| <img src="backgrounds/bondrewd-01.webp" alt="Bondrewd wallpaper 01" width="320"> | **3087 × 1737** |
| <img src="backgrounds/bondrewd-02.webp" alt="Bondrewd wallpaper 02" width="320"> | **2048 × 1152** |
| <img src="backgrounds/bondrewd-03.webp" alt="Bondrewd wallpaper 03" width="320"> | **1856 × 1044** |
| <img src="backgrounds/bondrewd-04.webp" alt="Bondrewd wallpaper 04" width="320"> | **1920 × 1080** |

## What's Included

```text
.
├── colors.toml              # Omarchy v4 palette — the core of the theme
├── alacritty.toml           # Standalone Alacritty colors matching the palette
├── preview.png              # Theme preview (matches bondrewd-01)
├── backgrounds/
│   ├── bondrewd-01.webp     # 3087 × 1737
│   ├── bondrewd-02.webp     # 2048 × 1152
│   ├── bondrewd-03.webp     # 1856 × 1044
│   └── bondrewd-04.webp     # 1920 × 1080
└── .aether-managed          # Marker noting the palette was generated with Aether
```

## Color Palette

| Role                           | Hex       |
| ------------------------------ | --------- |
| Mode                           | `dark`    |
| Accent                         | `#8d6dac` |
| Background                     | `#05010B` |
| Dark background                | `#040108` |
| Darker background              | `#030106` |
| Lighter background / selection | `#1e1a23` |
| Selection foreground           | `#ffffff` |
| Foreground                     | `#FFFFFF` |
| Dark foreground                | `#bfbfbf` |
| Light / bright foreground      | `#ffffff` |
| Muted                          | `#636167` |

| Color   | Normal    | Bright    |
| ------- | --------- | --------- |
| Red     | `#b07fb1` | `#cc90ce` |
| Orange  | `#bc92bd` | —         |
| Yellow  | `#ffccff` | `#ffc6ff` |
| Green   | `#bab5ff` | `#d0c8ff` |
| Cyan    | `#dec3ff` | `#f7d5ff` |
| Blue    | `#8d6dac` | `#a57ecc` |
| Magenta | `#c691dc` | `#e49fff` |
| Brown   | `#715871` | —         |

## License

The theme configuration files (`colors.toml`, `alacritty.toml`, and the README)
are licensed under the [MIT License](LICENSE).

The wallpapers in `backgrounds/` and `preview.png` are third-party artwork and
are **not** covered by the MIT License. All rights remain with their respective
artists.

## Credits & Notes

- **Character:** Bondrewd from _Made in Abyss_, created by Akihito Tsukushi.
- **Palette:** Generated with Aether for Omarchy v4.
- **Wallpapers:** Fan artwork and illustrations of Bondrewd; all rights remain with their original artists. No ownership is claimed.
- This is an unofficial fan-made theme, not affiliated with Omarchy or the _Made in Abyss_ rights holders.
