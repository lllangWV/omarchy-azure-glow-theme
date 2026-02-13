# Omarchy Azure Glow Theme

A deep midnight blue theme with electric cyan and azure accents for [Omarchy](https://omarchy.org). Features glowing blue highlights against an abyss-dark background, evoking a futuristic neon cityscape.

![](preview.png)

## Installation

To install this theme either use the Omarchy TUI selecting `Themes > Install` and copying the URL of this repo or running:

```bash
omarchy-theme-install https://github.com/lllangWV/omarchy-azure-glow-theme
```

in your terminal.

## VS Code / Cursor Theme

This theme includes a matching VS Code and Cursor color theme in the `vscode/` directory. To install:

```bash
cd vscode
npm install -g @vscode/vsce
vsce package
code --install-extension azure-glow-0.1.0.vsix
cursor --install-extension azure-glow-0.1.0.vsix
```

Or install directly from the extensions directory by copying `vscode/` into your VS Code extensions folder.

## Color Palette

| Role | Color | Hex |
|------|-------|-----|
| Background | Deep midnight | `#0A0E14` |
| Foreground | Icy white | `#E6F0FF` |
| Primary | Vivid sky blue | `#64B5F6` |
| Secondary | Electric cyan | `#00CFFF` |
| Accent | Bright sky blue | `#40C4FF` |
| Success | Bright aqua | `#4DD0E1` |
| Info | Neon cyan | `#00E5FF` |
| Warning | Soft light blue | `#81D4FA` |
| Muted | Stormy teal | `#355A66` |
| Dark | Deeper midnight | `#041019` |
