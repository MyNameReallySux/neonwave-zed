# Neonwave for Zed

A synthwave neon theme for the [Zed](https://zed.dev) editor. Ships two variants:

- **Neonwave Dark** — a near-black violet canvas (`#0a0712`) with a royal-purple accent (`#a084ff`) and neon syntax: hot-pink keywords, cyan functions, neon-green strings, sunset-orange numbers.
- **Neonwave Light** — a warm off-white canvas (`#fafaf7`) with a deeper purple accent (`#5b2fbe`), using the darker end of the same hue ramp so it stays readable on a bright background.

Both are derived from the [Neonwave design system](https://chriscoppola.me) — the same tokens that drive the site.

## Install

### From the Zed extension store (recommended)

1. Open the command palette (`Cmd/Ctrl-Shift-P`) → **zed: extensions**.
2. Search for **Neonwave** and install.
3. Open the theme selector (`Cmd/Ctrl-K Cmd/Ctrl-T`) → pick **Neonwave Dark** or **Neonwave Light**.

> Pending acceptance into the [Zed extension registry](https://github.com/zed-industries/extensions). Until then, use the manual install below.

### Manual install

Drop the theme file into your Zed themes directory, then pick it in the theme selector:

| OS            | Themes directory                          |
| ------------- | ----------------------------------------- |
| macOS / Linux | `~/.config/zed/themes/`                   |
| Windows       | `%APPDATA%\Zed\themes\`                    |

```sh
# macOS / Linux
mkdir -p ~/.config/zed/themes
curl -o ~/.config/zed/themes/neonwave.json \
  https://raw.githubusercontent.com/MyNameReallySux/neonwave-zed/main/themes/neonwave.json
```

```powershell
# Windows (PowerShell)
$dir = "$env:APPDATA\Zed\themes"
New-Item -ItemType Directory -Force $dir | Out-Null
Invoke-WebRequest `
  -Uri https://raw.githubusercontent.com/MyNameReallySux/neonwave-zed/main/themes/neonwave.json `
  -OutFile "$dir\neonwave.json"
```

Zed hot-reloads themes in that folder — no restart needed.

### As a dev extension

To hack on it locally: command palette → **zed: install dev extension** → select this repo's root. Zed loads `extension.toml` and the `themes/` folder directly.

## Palette

| Role             | Dark        | Light       |
| ---------------- | ----------- | ----------- |
| Background       | `#0a0712`   | `#fafaf7`   |
| Foreground       | `#f1ecfa`   | `#1a1a1a`   |
| Accent           | `#a084ff`   | `#5b2fbe`   |
| Keyword / tag    | `#ff2e88`   | `#b71b6e`   |
| Function         | `#00f0ff`   | `#00707c`   |
| String           | `#00ffa3`   | `#007d4f`   |
| Number / const   | `#ff7e33`   | `#c25a14`   |
| Type             | `#b59eff`   | `#5b2fbe`   |
| Comment          | `#7a7392`   | `#8d8a82`   |

## License

[MIT](./LICENSE) © Chris Coppola
