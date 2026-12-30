# Agata GTK Theme

**v1.1.7**

Agata is a modern desktop theme for **GTK 3 and GTK 4**, with matching styles for **GNOME Shell, Cinnamon, XFCE** and other GTK-based applications.

It is available in two color editions, **Nord** and **Gruvbox**, each with **Dark** and **Light** variants.

| Edition | Character | Dark | Light |
|---|---|---|---|
| **Nord** | Muted blue accents and cool blue-gray surfaces, based on the Nord palette | `#303744` / `#81A1C1` | `#ECEFF4` / `#81A1C1` |
| **Gruvbox** | Warm, earthy tones based on the Gruvbox palette | `#282828` / `#83A598` | `#F9F5D7` / `#458588` |

The four themes are installed as:

- `Agata-Nord-Dark`
- `Agata-Nord-Light`
- `Agata-Gruvbox-Dark`
- `Agata-Gruvbox-Light`

The theme is ready to use — **no compilation is required**. The installer uses Bash and installs the themes for the current user without requiring `sudo`.

---

## Features

- Nord and Gruvbox color editions.
- Dark and Light variants.
- GTK 3 and GTK 4 styling.
- GNOME Shell support for GNOME 46–51.
- Version-specific GNOME Shell component implementations.
- Cinnamon desktop styling.
- XFCE/XFWM styling.
- XFCE panel and menu styling.
- Optional GTK 4/libadwaita integration.
- Ready-to-use theme files.
- User-local installation without administrator privileges.

---

## Supported Desktop Environments

| Desktop Environment | Supported components |
|---|---|
| **GNOME** | GTK 3, GTK 4 and GNOME Shell |
| **Cinnamon** | GTK and Cinnamon desktop components |
| **XFCE** | GTK, XFWM, panel and menu |

Other GTK-based desktop environments may work as well, but are not part of the tested compatibility matrix.

---

## Requirements

- A desktop environment that supports GTK themes.
- **GNOME Shell:** the **User Themes** extension is required to load the Shell theme.
- **GTK 2 applications:** `gtk-engine-murrine` may be required by some distributions.

### GNOME User Themes extension

On distributions that package the extension separately, install and enable **User Themes** before applying the GNOME Shell theme.

The extension can also be enabled with:

```bash
gnome-extensions enable user-theme@gnome-shell-extensions.gcampax.github.com
```

On Wayland, a newly installed extension may require logging out and back in before it becomes available.

---

## Installation

Download and extract the latest release.

Open a terminal in the Agata directory and run:

```bash
chmod +x install.sh
./install.sh
```

The interactive installer asks:

1. Which color edition — **Nord** or **Gruvbox**.
2. Which variant — **Dark**, **Light** or **Both**.
3. Whether to enable optional **GTK 4/libadwaita** integration.

### Command-line installation

```bash
./install.sh install nord both
./install.sh install gruvbox dark --libadwaita
./install.sh install nord both --dest /path/to/themes
./install.sh --help
```

Themes are installed to:

```text
~/.local/share/themes/
```

Running the installer again completely replaces an installed Agata theme, allowing the installation to be updated safely.

---

## Applying the Theme

### GNOME

Select the theme in **GNOME Tweaks → Appearance**.

Alternatively:

```bash
gsettings set org.gnome.desktop.interface gtk-theme 'Agata-Nord-Dark'
gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'
gsettings set org.gnome.shell.extensions.user-theme name 'Agata-Nord-Dark'
```

Use `Agata-Nord-Light`, `Agata-Gruvbox-Dark` or `Agata-Gruvbox-Light` as desired.

### Cinnamon

Open:

**System Settings → Themes**

Then select the Agata theme for the available desktop theme components.

### XFCE

Open:

**Settings → Appearance → Style**

and:

**Settings → Window Manager → Style**

GTK 3 applications normally update immediately. GTK 4 applications may need to be restarted, and GNOME Shell reloads when the Shell theme is switched.

---

## GNOME Shell

Agata provides dedicated GNOME Shell component sets for:

- GNOME 46
- GNOME 47
- GNOME 48
- GNOME 49
- GNOME 50
- GNOME 51

The installer detects the installed GNOME Shell version and applies the corresponding component set.

Each supported GNOME version has its own complete component set. Components that remain compatible are carried forward into the newer version, while components that changed are maintained separately for that GNOME release.

This keeps GNOME Shell styling organized by version and avoids accumulating unrelated CSS overrides from multiple GNOME releases.

---

## GTK 4 and libadwaita

GTK 4/libadwaita integration is optional.

For example:

```bash
./install.sh install nord light --libadwaita
```

When enabled, the installer links the selected theme's `gtk-4.0` directory to:

```text
~/.config/gtk-4.0
```

If an existing configuration is found and does not belong to Agata, it is backed up before the new configuration is installed.

The link is independent of the theme selected in your desktop settings. Changing the theme there (for example, from light to dark) does **not** update `~/.config/gtk-4.0`, and GTK 4 applications may then show dark icons on a dark background, or light icons on a light one. After switching variants, point the link to the matching theme (this example assumes a per-user installation):

```bash
ln -sfn ~/.local/share/themes/Agata-Nord-Dark/gtk-4.0 ~/.config/gtk-4.0
```

Use `-n` so the existing link is replaced, and only run it if `~/.config/gtk-4.0` is already a link. Then close and reopen the affected applications.

Some libadwaita applications may still ignore parts of a third-party theme depending on the application and installed libadwaita version.

---

## Uninstallation

Remove Nord:

```bash
./install.sh remove nord both
```

Remove Gruvbox:

```bash
./install.sh remove gruvbox both
```

Remove all Agata themes:

```bash
./install.sh remove all
```

Remove the GTK 4/libadwaita configuration:

```bash
./install.sh remove-libadwaita
```

---

## Wallpapers

Matching 4K (3840×2160) wallpapers are included with the project for the four Agata variants:

- Nord Dark
- Nord Light
- Gruvbox Dark
- Gruvbox Light

Link: [wallpapers](https://github.com/deividsonorio/agata-gtk-theme/tree/main/wallpapers)

---

## Compatibility

Agata has been tested on the following systems:

### GNOME

| Distribution | Desktop |
|---|---|
| Fedora 41 | GNOME 47 |
| Fedora 42 | GNOME 48 |
| Fedora 43 | GNOME 49 |
| Fedora 44 | GNOME 50 |
| Fedora 45 | GNOME 51 |
| Zorin OS 18.1 | GNOME 46|
| Ubuntu 24.04 LTS | GNOME 46 |
| Ubuntu 26.04 LTS | GNOME 50|

### XFCE

| Distribution | Desktop |
|---|---|
| Fedora 44 | XFCE |
| Fedora 45 | XFCE |
| MX Linux 25.3 | XFCE |
| Linux Mint XFCE 22.3 | XFCE |
| Xubuntu 26.10 | XFCE |

### Cinnamon

| Distribution | Desktop |
|---|---|
| Linux Mint Cinnamon 22.3 | Cinnamon |

The appearance may vary depending on the desktop environment, GTK version, compositor and installed extensions.

---

## What's New in v1.1.7

- New 4K wallpapers
    - The four wallpapers were replaced with new 3840×2160 versions (the previous ones were Full HD, 1920×1080).
- Cinnamon: fix unreadable media controls in the Light variants
    - In Agata-Nord-Light and Agata-Gruvbox-Light, the sound applet player card had a dark gray background with dark text and icons on top of it. It now uses a light surface from each palette, including the track information over the album art.
    - The same fix applies to the player selection submenu and to the application menu context menu.
- GTK 4: fix hard-to-see header bar buttons in Velocitty
    - The header bar of Velocitty terminal windows (background, title, buttons and window controls) now follows the terminal palette instead of the theme colors.
- Document that changing the desktop theme does not update the GTK 4/libadwaita link (see [GTK 4 and libadwaita](#gtk-4-and-libadwaita)).

If you installed a previous version, reinstall the theme with `install.sh` to get the fixes.

---

## What's New in v1.1.6

- Fix the GTK 2 theme in the Light variants
    - Agata-Nord-Light and Agata-Gruvbox-Light shipped the same GTK 2 files as the Dark variants, so GTK 2 applications (e.g. Eclipse/SWT) rendered dark even with a Light theme selected.
    - The Light variants now ship a light `gtkrc` color scheme and light-surface GTK 2 assets (buttons, entries, borders, checkboxes and other widgets).
- Match the GTK 2 theme to each Agata palette (Light and Dark)
    - The `gtkrc` color scheme now uses the same colors as the GTK 3 theme of each variant (background, base, text, selection, title bar, menu, tooltip and links), instead of generic gray/blue colors.
    - The accent-colored GTK 2 assets (checked checkboxes, radio buttons, active entries and combo boxes) now use each theme accent: Nord `#81A1C1`, Gruvbox Light `#458588` and Gruvbox Dark `#83A598`.
- Plank: the dock background now follows the theme background in each variant, instead of the same dark color in all themes.
- Cinnamon: fix the notification background color in the Gruvbox themes
    - Gruvbox Light now uses a light Gruvbox cream (`#FBF1C7`) instead of the Nord Light gray-blue.
    - Gruvbox Dark now uses `#282828`.

If you installed a previous version, reinstall the theme with `install.sh` to get the fixes.

---

## What's New in v1.1.5

- Fix GTK 3 theme parsing errors (e.g. `Theme parsing error: gtk.css: Junk at end of value for background-color` when launching Nemo)
    - Remove the unsupported `!important` flag from the dialog button rules in the GTK 3 and GTK 4 stylesheets. The GTK CSS parser does not accept it, which invalidated those declarations.
- Fix GTK 4 theme parsing errors
    - Replace the GTK 3-only `gtkmix()` color function with the equivalent precomputed colors (Chromium window/header bar backdrops and sidebar pane banners).
    - Fix the invalid `filter: Opacity(var(0.35))` value on disabled expander row arrows.
    - Fix the malformed `border-radius` on the header bar title bar.
- Fix the color swatch "add color" button selector (`colorswatch#add-color-button`) in all themes. It had been accidentally replaced by a color hex value, which made the selector invalid in some themes and ineffective in the others.
- Xfce Panel color correction for the Gruvbox Light theme (panel background and border colors).

If you installed a previous version, reinstall the theme with `install.sh` to get the fixes.

---

## What's New in v1.1.4

- Improve Cinnamon 6.x CSS coverage
    - Add missing calendar selectors for event dots and non-today selected days (.calendar-day-event-dot*, .calendar-not-today) for Cinnamon 6.4+.
    - Add styles for the newer media keys OSD, workspace switch OSD indicators, and resize popup, matching the existing OSD appearance.
    - Add Cinnamon 6.x on-screen keyboard (vkeyboard) and word suggestion styling while keeping legacy keyboard selectors.
    - Add IBus candidate popup styling.
    - Add corner bar applet styling.
    - Add support for newer Cinnamon dialog classes (dialog/message/prompt/polkit/audio device selection) while keeping legacy modal/run dialog selectors.
    - Add grouped window list notification badge and scrollbox button styling, plus missing appmenu container selectors.
    - Replace the debug red/green workspace thumbnail indicator border with theme accent colors.
    - Fix the authentication/password prompt: make the password label, hint text, and peek-password icon readable in the light theme, style the capslock warning icon, and set a stable password entry width so the field no longer grows while typing.

---

## Credits

Agata is based on the **Jasper GTK Theme** by **vinceliuice**.

The color editions follow the **Nord** and **Gruvbox** palettes.

---

## License

Released under the **MIT License**.

See [`LICENSE`](LICENSE) for the complete license text.