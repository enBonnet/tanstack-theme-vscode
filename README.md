<div align="center">
<h1>TanStack Theme for Visual Studio Code</h1>

[![Version](https://img.shields.io/visual-studio-marketplace/v/enbonnet.tanstack-theme?color=50B195&style=for-the-badge&label=VS%20Marketplace)](https://marketplace.visualstudio.com/items?itemName=enbonnet.tanstack-theme)
[![Open VSX Version](https://img.shields.io/open-vsx/v/enBonnet/tanstack-theme?color=BA704B&style=for-the-badge&label=Open%20VSX)](https://open-vsx.org/extension/enBonnet/tanstack-theme)
[![Downloads](https://img.shields.io/visual-studio-marketplace/d/enbonnet.tanstack-theme?color=6AAB2E&style=for-the-badge&label=Downloads)](https://marketplace.visualstudio.com/items?itemName=enbonnet.tanstack-theme)

<img src="./images/icon.png" alt="TanStack Theme for Visual Studio Code" width="200">
</div>

## Table of Contents

- [Features](#features)
- [Preview](#preview)
- [Color Palette](#color-palette)
- [Supported Languages](#supported-languages)
- [Installation](#installation)
- [Using the Theme](#using-the-theme)
- [Development](#development)
- [Contributing](#contributing)
- [Credits](#credits)
- [License](#license)

## Features

- Dark theme with tropical ocean-inspired accents from the TanStack brand palette
- Optimized for long coding sessions with carefully balanced contrast
- Two variants: **Standard** (vibrant, tropical) and **Soft** (desaturated for reduced eye strain)
- Explicit scoping for 30+ languages and dialects
- Semantic highlighting support

## Preview

### Base Theme
<div align="center">
<img src="./images/screenshots/base.png" alt="TanStack Theme Base" width="600">
</div>

### Soft Variant
<div align="center">
<img src="./images/screenshots/soft.png" alt="TanStack Theme Soft" width="600">
</div>

## Color Palette

| Role | Color | Hex | Preview |
|------|-------|-----|---------|
| Background | Deep Ocean | `#0F2A35` | ![#0F2A35](https://placehold.co/20x20/0F2A35/0F2A35) |
| Foreground | White | `#F3F3F3` | ![#F3F3F3](https://placehold.co/20x20/F3F3F3/F3F3F3) |
| Selection | Ocean Highlight | `#1E4555` | ![#1E4555](https://placehold.co/20x20/1E4555/1E4555) |
| Comments | Deep Teal | `#3B7E9F` | ![#3B7E9F](https://placehold.co/20x20/3B7E9F/3B7E9F) |
| Cyan | Teal | `#50B195` | ![#50B195](https://placehold.co/20x20/50B195/50B195) |
| Green | Grassy Green | `#6AAB2E` | ![#6AAB2E](https://placehold.co/20x20/6AAB2E/6AAB2E) |
| Orange | Coral | `#F68453` | ![#F68453](https://placehold.co/20x20/F68453/F68453) |
| Red | Coral Red | `#D05952` | ![#D05952](https://placehold.co/20x20/D05952/D05952) |
| Purple | Copper | `#BA704B` | ![#BA704B](https://placehold.co/20x20/BA704B/BA704B) |
| Yellow | Lime | `#E7E659` | ![#E7E659](https://placehold.co/20x20/E7E659/E7E659) |

### UI Variants

| Variable | Hex | Purpose |
|----------|-----|---------|
| BGDarker | `#061419` | Darkest panels |
| BGDark | `#0A1D25` | Dark sidebars/status bar |
| BG | `#0F2A35` | Main editor background |
| BGLight | `#163845` | Mid-tone panels |
| BGLighter | `#1E4555` | Hover states/highlights |

### ANSI Terminal Colors

| ANSI | Name | Normal | Bright |
|------|------|--------|--------|
| 0/8 | Black | `#0A1D25` | `#3B7E9F` |
| 1/9 | Red | `#D05952` | `#E06A62` |
| 2/10 | Green | `#6AAB2E` | `#7FC040` |
| 3/11 | Yellow | `#E7E659` | `#F0F070` |
| 4/12 | Blue | `#BA704B` | `#D08A5F` |
| 5/13 | Magenta | `#D05952` | `#E07066` |
| 6/14 | Cyan | `#50B195` | `#65C8A8` |
| 7/15 | White | `#F3F3F3` | `#FFFFFF` |

## Supported Languages

This theme includes explicit scoping fixes for the following languages and dialects:

| Language | Scoping | Language | Scoping |
|----------|---------|----------|---------|
| JavaScript (JS) | `variable.other.constant.js` | TypeScript (TS) | `variable.other.constant.ts` |
| JSX | `variable.other.constant.js`, `support.class.component.jsx` | TSX | `variable.other.constant.tsx`, `support.class.component.tsx` |
| C | `storage.type.c` | C++ | generic |
| C# | `keyword.type.cs`, `storage.type.cs` | Go | `source.go storage.type` |
| Java | `source.java storage.type` | Groovy | `source.groovy storage.type` |
| Kotlin | `storage.type.kotlin` | Scala | `storage.type.scala` |
| Dart | `storage.type.dart` | Swift | `storage.type.attribute.swift` |
| ObjC | `storage.type.objc` | PHP | `storage.type.php` |
| Python | docstrings | Ruby | `variable.other.readwrite.instance.ruby` |
| Rust | `storage.class.std.rust`, `storage.type.core.rust` | Haskell | `storage.type.haskell` |
| OCaml | `storage.type.ocaml` | Elixir | `storage.type.elixir` |
| Lua | `support.function.any-method.lua` | Perl | `constant.other.key.perl` |
| Shell | `source.shell variable.other` | PowerShell | `source.powershell` |
| SCSS | `meta.attribute-selector.scss` | CSS | `punctuation.separator.list.comma.css` |
| YAML | `entity.name.tag.yaml` | TOML | `entity.name.section.toml` |
| GraphQL | `entity.name.fragment.graphql` | Markdown | `markup.heading.markdown` |
| Makefile | `meta.scope.prerequisites.makefile` | CoffeeScript | `meta.variable.assignment.destructured.object.coffee` |
| Vue | `punctuation.section.embedded.begin.vue` | Svelte | `punctuation.section.embedded.begin.svelte` |
| Prisma | `storage.type.prisma` | Terraform/HCL | `storage.type.hcl` |

Additional languages (R, SQL, Dockerfile, JSON, XML, etc.) are covered by the general purpose scoping rules.

## Installation

### VS Code Marketplace
[![VS Code Marketplace](https://img.shields.io/visual-studio-marketplace/v/enbonnet.tanstack-theme?style=for-the-badge&label=VS%20Code%20Marketplace&color=50B195)](https://marketplace.visualstudio.com/items?itemName=enbonnet.tanstack-theme)

### Open VSX Registry
[![Open VSX Registry](https://img.shields.io/open-vsx/v/enBonnet/tanstack-theme?style=for-the-badge&label=Open%20VSX%20Registry&color=BA704B)](https://open-vsx.org/extension/enBonnet/tanstack-theme)

## Using the Theme

1. Open the Command Palette (`Ctrl+Shift+P` or `Cmd+Shift+P`)
2. Type "Preferences: Color Theme" and press Enter
3. Search for "TanStack Theme"
4. Select either "TanStack Theme" or "TanStack Theme Soft" from the list

### Recommended Settings

For the best experience, add these to your `settings.json`:

```json
{
  "workbench.colorTheme": "TanStack Theme",
  "editor.fontFamily": "'JetBrains Mono', Monaco, Menlo, 'Courier New', monospace",
  "editor.fontSize": 16,
  "editor.lineHeight": 1.5,
  "editor.fontWeight": "600",
  "editor.wordWrap": "on"
}
```

- [JetBrains Mono](https://www.jetbrains.com/lp/mono/)

## Theme Variants

- **TanStack Theme** — Vibrant, high-contrast tropical version
- **TanStack Theme Soft** — Desaturated version for reduced eye strain

## Development

### Prerequisites

- [Node.js](https://nodejs.org/) (v18+)
- [pnpm](https://pnpm.io/) or npm

### Setup

```bash
# Install dependencies
pnpm install

# Build the theme
pnpm run build

# Package the extension
pnpm run package
```

### Project Structure

```
├── src/
│   └── tanstack.yml      # Theme source file (YAML)
├── theme/
│   ├── tanstack.json     # Generated theme
│   └── tanstack-soft.json
├── scripts/
│   ├── build.js          # Build script
│   └── generate.js       # Theme generator
└── images/
    └── icon.png          # Extension icon
```

## Contributing

Contributions are welcome! If you find any issues or have suggestions for improvements, please feel free to:

1. Open an [issue](https://github.com/enbonnet/tanstack-theme-vscode/issues)
2. Submit a pull request
3. Share your feedback

## Stay Updated

For updates, star this repository and follow me on [GitHub](https://github.com/enbonnet).

## Credits

- Inspired by the beautiful [TanStack](https://tanstack.com/) brand colors and tropical design aesthetic
- Based on the [Dracula Theme](https://draculatheme.com/) schema, with colors adapted from the TanStack brand palette featuring ocean/beach aesthetics
- Thanks to all contributors who help improve this theme

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

<div align="center">
Made by <a href="https://enbonnet.com">Ender Bonnet</a>
</div>
