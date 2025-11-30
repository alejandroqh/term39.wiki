# Themes

TERM39 includes 13 built-in themes inspired by classic DOS applications.

---

## Using Themes

### Command Line

```bash
term39 --theme <theme_name>
```

### Settings Window

Press `s` to open settings, then click on "Theme" to cycle through available themes.

---

## Available Themes

| Theme | Aliases | Description |
|-------|---------|-------------|
| `classic` | - | DOS-inspired blue and cyan (default) |
| `monochrome` | - | Grayscale black and white |
| `dark` | - | Modern dark theme |
| `dracu` | `darcula`, `intellij` | IDE-inspired dark purple |
| `green_phosphor` | `green` | Green CRT monitor style |
| `amber` | `orange` | Amber/orange CRT style |
| `ndd` | - | Norton Disk Doctor - Cyan on blue |
| `qbasic` | `basic`, `edit` | QBasic/MS-DOS Edit - Yellow on blue |
| `turbo` | `pascal` | Turbo Pascal - Yellow on grey/blue |
| `norton_commander` | `nc` | Norton Commander - Cyan file manager |
| `xtree` | `xt` | XTree - Yellow on blue file manager |
| `wordperfect` | `wp` | WordPerfect - White on blue |
| `dbase` | `db` | dBASE - Cyan on blue database |

---

## Theme Previews

### Classic (Default)
Blue desktop background with cyan window borders. The quintessential DOS look.

### Monochrome
Clean grayscale theme for maximum readability and minimal distraction.

### Dark
Modern dark theme with muted colors, easier on the eyes in low-light environments.

### Dracula
Purple-accented dark theme inspired by the popular Dracula color scheme.

### Green Phosphor
Nostalgic green-on-black CRT monitor aesthetic from early computing.

### Amber
Warm amber/orange monochrome theme reminiscent of amber CRT displays.

### NDD (Norton Disk Doctor)
Cyan interface on blue background, inspired by Norton utilities.

### QBasic
Bright yellow on blue, matching the classic Microsoft QBasic IDE.

### Turbo (Pascal)
Yellow text on grey/blue background from Borland's Turbo Pascal.

### Norton Commander
Cyan dual-pane file manager aesthetic.

### XTree
Yellow on blue inspired by the XTree file manager.

### WordPerfect
Clean white on blue from the classic word processor.

### dBASE
Cyan on blue database application style.

---

## Terminal Tinting

By default, terminal output preserves native ANSI colors. Enable tinting to transform terminal colors to match your theme:

```bash
term39 --theme green_phosphor --tint-terminal
```

This creates a cohesive monochrome look where all terminal output matches the theme palette.

---

## Screenshots

Theme screenshots are available in the [repository assets](https://github.com/alejandroqh/term39/tree/main/assets/themes).

---

## See Also

- [Configuration](Configuration)
- [Installation](Installation)
