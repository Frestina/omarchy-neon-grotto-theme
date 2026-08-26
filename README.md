# Neon Grotto

A dark [Omarchy](https://omarchy.org/) theme — deep indigo lit by electric cyan, violet and hot pink.

![Neon Grotto palette](docs/palette.png)

## Install

```bash
omarchy theme install https://github.com/Frestina/omarchy-neon-grotto-theme.git
omarchy theme set "Neon Grotto"
```

## Palette

| Role | Hex | | Role | Hex |
|---|---|---|---|---|
| `background` | `#0d0922` | | `red` | `#f7415f` |
| `dark_background` | `#090618` | | `orange` | `#ff9157` |
| `darker_background` | `#040310` | | `yellow` | `#ffd45b` |
| `lighter_background` | `#1a1442` | | `green` | `#a8d45f` |
| `selection` | `#463691` | | `cyan` | `#28c8f0` |
| `muted` | `#7a6bb3` | | `blue` | `#4f8ffb` |
| `accent` | `#9b7bff` | | `magenta` | `#e86fc9` |
| `foreground` | `#ded8f2` | | `brown` | `#6d4550` |
| `dark_foreground` | `#847aae` | | | |
| `light_foreground` | `#c7bfe8` | | | |
| `bright_foreground` | `#fcfbfc` | | | |

## Contrast

Every syntax and foreground color was checked against the background with the
WCAG relative-luminance formula. Nothing falls below **4.24:1**.

| | Ratio |
|---|---|
| foreground | 14.09:1 |
| comments (`muted`) | 4.24:1 |
| punctuation (`dark_foreground`) | 4.98:1 |
| red (tightest accent) | 5.44:1 |
| text on panels | 12.44:1 |

Comments sit above the ~3.3–3.4:1 typical of Catppuccin, Dracula and Tokyo
Night, while staying clearly secondary to code.

`muted` is deliberately not pushed to full AA (4.5:1): Omarchy also uses it as
a *background* for secondary buttons and the active toolbar, so raising it
further trades readable comments for unreadable button labels. `#7a6bb3`
balances both roles.

## What it themes

The palette lives in a single `colors.toml`, which Omarchy renders through its
templates into every supported app:

Alacritty · Ghostty · Kitty · Foot · btop · Chromium · Helix · Neovim ·
VS Code · Hyprland · share picker · Omarchy shell/bar · gum · Obsidian ·
Claude Code · pi · icons (Yaru-purple) · keyboard RGB

No `neovim.lua` or `vscode.json` is shipped on purpose. Those files would pin a
third-party colorscheme that only *approximates* this palette; leaving them out
makes Omarchy generate the Neovim (`aether.nvim`) and VS Code themes from
`colors.toml` directly, so both match exactly.

## Backgrounds

Six 4K (3840×2160) wallpapers plus a generated `omarchy.png` in the theme color.
Cycle them with `omarchy theme bg next`.

## License

Theme files (`colors.toml`, `icons.theme`, docs) are MIT — see [LICENSE](LICENSE).

The wallpapers in `backgrounds/` are **not** covered by the MIT license. They
are from [Unsplash](https://unsplash.com/) and remain under the
[Unsplash License](https://unsplash.com/license), which permits free use,
modification and redistribution without attribution. They have been cropped to
16:9 and stripped of camera metadata.
