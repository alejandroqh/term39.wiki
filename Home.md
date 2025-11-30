Welcome to the term39 wiki!
# Welcome to the TERM39 Wiki

**TERM39** is a modern terminal multiplexer with a classic MS-DOS aesthetic, built in Rust. It provides a full-screen text-based interface with authentic DOS-style rendering, complete terminal emulation, and window management capabilities.

![TERM39 Logo](https://raw.githubusercontent.com/alejandroqh/term39/main/assets/ascii_logo.png)

---

## Quick Links

| Getting Started | Usage | Advanced |
|-----------------|-------|----------|
| [Installation](Installation) | [Keyboard Shortcuts](Keyboard-Shortcuts) | [Framebuffer Mode](Framebuffer-Mode) |
| [Building from Source](Building-from-Source) | [Mouse Controls](Mouse-Controls) | [Configuration](Configuration) |
| [Platform Support](Platform-Support) | [Window Mode](Window-Mode) | [Themes](Themes) |

---

## Features at a Glance

### Core Features

- **Retro DOS Aesthetic** - Classic blue-and-white color scheme with authentic box-drawing characters
- **Multiple Terminal Windows** - Create, drag, resize, minimize, and maximize windows
- **Window Management** - Automatic tiling, snap-to-corners, focus management with ALT+TAB
- **Session Persistence** - Auto-save/restore window layouts and terminal content
- **Command Launcher** - Quick command palette with `Ctrl+Space`
- **Clipboard Support** - System clipboard integration with drag-to-select and keyboard shortcuts

### Customization

- **13 Built-in Themes** - Classic, Dark, Monochrome, Green Phosphor, Amber, Dracula, NDD, QBasic, Turbo, Norton Commander, XTree, WordPerfect, dBASE
- **Character Set Options** - Unicode (default), Single-line Unicode, or ASCII compatibility mode
- **Terminal Tinting** - Optional theme-based color transformation for terminal output

### Platform Features

| Feature | Linux | macOS | Windows |
|---------|-------|-------|---------|
| Terminal Backend | OK | OK | OK |
| Framebuffer Mode | OK | - | - |
| Console Mouse | OK | - | - |
| System Clipboard | OK | OK | OK |
| Battery Indicator | OK | OK | OK |

---

## Quick Start

### Install

```bash
# From crates.io (recommended)
cargo install term39

# With framebuffer support (Linux only)
cargo install term39 --features framebuffer-backend
```

### Run

```bash
term39                    # Unicode mode (recommended)
term39 --ascii            # ASCII compatibility mode
term39 --theme dark       # With a different theme
```

### Essential Shortcuts

| Key | Action |
|-----|--------|
| `t` | New terminal window |
| `T` | New maximized terminal |
| `F2` / `ALT+TAB` | Switch windows |
| `Ctrl+Space` | Command launcher |
| `?` / `F1` | Help screen |
| `q` / `ESC` | Exit (from desktop) |

---

## Architecture Overview

TERM39 uses a layered architecture designed for performance and cross-platform compatibility:

```
┌─────────────────────────────────────────────────────────┐
│                    User Interface                       │
│  (Window Manager, UI Rendering, Input Handling)         │
├─────────────────────────────────────────────────────────┤
│                   Video Buffer                          │
│  (Double-buffered, Dirty Region Tracking)               │
├─────────────────────────────────────────────────────────┤
│                 Rendering Backend                       │
│  ┌─────────────────────┬───────────────────────────┐    │
│  │  Terminal Backend   │   Framebuffer Backend     │    │
│  │  (crossterm)        │   (/dev/fb0, Linux)       │    │
│  └─────────────────────┴───────────────────────────┘    │
├─────────────────────────────────────────────────────────┤
│               Terminal Emulation                        │
│  (VTE ANSI Parser, PTY Integration)                     │
└─────────────────────────────────────────────────────────┘
```

### Key Components

| Component | Description |
|-----------|-------------|
| **Video Buffer** | Double-buffered rendering with dirty region tracking for efficient updates |
| **Window Manager** | Z-order management, focus handling, drag/resize operations |
| **Terminal Emulator** | Full VT100/ANSI support via VTE parser with portable-pty |
| **Render Backend** | Abstraction layer supporting terminal and framebuffer rendering |
| **Mouse Input** | Unified input system supporting crossterm, raw `/dev/input`, and framebuffer modes |

---

## Version Information

- **Current Version**: 0.15.0
- **Rust Edition**: 2024
- **Minimum Rust Version**: 1.70+
- **License**: MIT

---

## Contributing

We welcome contributions! Please see our [Contributing Guidelines](https://github.com/alejandroqh/term39/blob/main/CONTRIBUTING.md) for details on:

- Code style and formatting
- Pull request process
- Issue reporting
- Development setup

---

## Support

- **Issues**: [GitHub Issues](https://github.com/alejandroqh/term39/issues)
- **Discussions**: [GitHub Discussions](https://github.com/alejandroqh/term39/discussions)
- **Source Code**: [GitHub Repository](https://github.com/alejandroqh/term39)

---

## Navigation

- [Home](Home) (you are here)
- [Installation](Installation)
- [Keyboard Shortcuts](Keyboard-Shortcuts)
- [Window Mode](Window-Mode)
- [Configuration](Configuration)
- [Themes](Themes)
- [Framebuffer Mode](Framebuffer-Mode)
- [FAQ](FAQ)
