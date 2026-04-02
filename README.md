# Stardew Valley Icon Theme for Zed

A port of the [vscode-stardew-icon-theme](https://github.com/nickcoutsos/vscode-stardew-icon-theme) by @kylap for the [Zed editor](https://zed.dev).

Replaces file icons in your project panel with charming Stardew Valley sprites.

## Themes

Includes three seasonal variants:

- **Stardew Valley** — Spring/Summer (default)
- **Stardew Valley (Autumn)** — Fall harvest palette
- **Stardew Valley (Winter)** — Icy winter palette

## Installation

### As a local extension (manual)

1. Copy this folder to your Zed extensions directory:
   - **macOS/Linux:** `~/.config/zed/extensions/stardew-valley-icons/`
   - **Windows:** `%USERPROFILE%\AppData\Roaming\Zed\extensions\stardew-valley-icons\`
2. Restart Zed.
3. Open the command palette and run `icon theme selector: toggle`.
4. Select **Stardew Valley**, **Stardew Valley (Autumn)**, or **Stardew Valley (Winter)**.

## File Type Mappings

Icons vary by season. The table below shows the default (Spring/Summer) icon, with seasonal variants noted.

| Icon | File Types | Extensions |
|------|-----------|------------|
| 🍓 Strawberry | CSS, SCSS, SASS, LESS, Stylus | `.css`, `.scss`, `.sass`, `.less`, `.styl` |
| 🍄 Red Mushroom | HTML, XHTML | `.html`, `.htm`, `.xhtml` |
| 🐈 Cat | JavaScript, JSX, MJS, CJS | `.js`, `.jsx`, `.mjs`, `.cjs` |
| 🐈 Sitting Cat | Test snapshots, JS/TS/Vue/Svelte tests | `.snap`, `*.test.*`, `*.spec.*` |
| 🌻 Sunflower | JSON, JSONC, JSON5, XML, Data files | `.json`, `.jsonc`, `.json5`, `.xml`, `.xsd`, `.xsl`, `.csv`, `.xls`, `.xlsx` |
| 🔑 Key | Lock files | `.lock`, `yarn.lock` |
| 🌼 Dandelion | ESLint config, Audio files | `.eslintrc*`, `.eslintignore`, `.mp3`, `.wav`, `.ogg`, `.flac`, `.aac` |
| 🌸 Sweet Pea | Prettier config | `.prettierrc*`, `.prettierignore` |
| 🌿 Parsnip | Git config/ignore | `.gitignore`, `.gitattributes`, `.gitmodules` |
| 🪵 Wood | Log files, Terraform | `.log`, `changelog`, `.tf`, `.tfvars` |
| 🌱 Summer Seeds | Images, Video, Tailwind | `.jpg`, `.jpeg`, `.gif`, `.png`, `.bmp`, `.ico`, `.webp`, `.avif`, `.mp4`, `.mov`, `.avi`, `.webm`, `.mkv`, `tailwind.config.*` |
| 📖 Book | Markdown | `.md`, `.mdx`, `.markdown`, `readme`, `contributing` |
| 📜 Scroll | Babel, License, PDF | `.babelrc*`, `license`, `licence`, `.pdf` |
| 📦 Bundle (Yellow) | package.json, Docker, Archives | `package.json`, `package-lock.json`, `pnpm-lock.yaml`, `bun.lockb`, `Dockerfile`, `.dockerignore`, `docker-compose.*`, `.zip`, `.tar`, `.gz`, `.rar`, `.7z` |
| 🍇 Grape | GraphQL, Prisma | `.graphql`, `.gql`, `.prisma` |
| 🐟 Blobfish | Jest config | `jest.config.*` |
| 🍎 Apple | Apollo config | `apollo.config.*` |
| 🌿 Tea Bush | Bazel, Makefile | `Makefile`, `BUILD` |
| 🥬 Leek | TypeScript, TSX | `.ts`, `.tsx`, `tsconfig.json`, `tsconfig.build.json` |
| 🦀 Crab | Rust | `.rs`, `Cargo.toml`, `Cargo.lock` |
| 🥬 Bok Choy | Python | `.py`, `.pyw`, `.pyi`, `requirements.txt`, `Pipfile`, `pyproject.toml`, `poetry.lock` |
| 🧶 Fiber | YAML | `.yaml`, `.yml` |
| ☕ Coffee Bean | TOML, Java, SQL | `.toml`, `.java`, `.sql` |
| 🧄 Garlic | Shell scripts, Env files | `.sh`, `.bash`, `.zsh`, `.fish`, `.bat`, `.cmd`, `.ps1`, `.env`, `.env.*` |
| ✨ Spangle | SVG icons, Vite | `.svg`, `vite.config.*` |
| 🥞 Pancakes | Config files | Various config files |
| 🍈 Melon | Vue, PHP, Swift | `.vue`, `.php`, `.php3`, `.php4`, `.php5`, `.phtml`, `.swift` |
| 📦 Bundle (Orange) | Svelte, Ruby, Kotlin, C# | `.svelte`, `.rb`, `.erb`, `.gemspec`, `.rake`, `.kt`, `.kts`, `.cs` |
| 🐕 Dog | Astro, Go | `.astro`, `.go`, `go.mod`, `go.sum` |
| ⬜ Quartz | C, C++ | `.c`, `.h`, `.cpp`, `.cc`, `.cxx`, `.hpp`, `.hxx` |

### Seasonal Variants

| Category | Spring/Summer | Autumn | Winter |
|----------|--------------|--------|--------|
| Default | Starfruit | Pumpkin | Crystal Fruit |
| CSS | Strawberry | Chanterelle | Crocus |
| JavaScript | Cat | Pumpkin | Coffee |
| TypeScript | Leek | Beet | Snow Yam |
| HTML | Red Mushroom | Red Mushroom | Holly |
| JSON | Sunflower | Sunflower | Pearl |
| Images | Summer Seeds | Fall Seeds | Winter Seeds |
| Markdown | Book | Book | Book |
| Git | Parsnip | Corn | Maple Stump (Winter) |
| ESLint | Dandelion | Common Mushroom | Magnifying Glass |
| Prettier | Sweet Pea | Purple Mushroom | Winter Root |
| Package | Bundle (Yellow) | Autumn's Bounty | Bundle (Teal) |
| Shell | Garlic | Garlic | Garlic |
| Vue | Melon | Eggplant | Crystal Fruit |
| Svelte | Bundle (Orange) | Cranberries | Wine |
| Astro | Dog | Yam | Roots Platter |
| Ruby | Bundle (Orange) | Cranberries | Wine |
| Go | Dog | Yam | Roots Platter |
| Java | Coffee Bean | Coffee Bean | Coffee |
| Kotlin | Bundle (Orange) | Cranberries | Wine |
| Swift | Melon | Eggplant | Crystal Fruit |
| C# | Bundle (Orange) | Cranberries | Wine |
| Docker | Bundle (Yellow) | Autumn's Bounty | Bundle (Teal) |
| Python | Bok Choy | Artichoke | Winter Root |
| YAML | Fiber | Wheat | Nautilus Shell |
| SVG | Spangle | Fairy Rose | Iridium Quality |
| Config | Pancakes | Hazelnut | Lucky Lunch |
| Vite | Spangle | Fairy Rose | Iridium Quality |
| Webpack | Bundle (Yellow) | Autumn's Bounty | Bundle (Teal) |
| Tailwind | Summer Seeds | Fall Seeds | Winter Seeds |
| Audio | Dandelion | Common Mushroom | Crocus |
| Font | Spangle | Fairy Rose | Iridium Quality |
| Archive | Bundle (Yellow) | Autumn's Bounty | Bundle (Teal) |
| Data | Sunflower | Sunflower | Pearl |

## Notes

 Icons are all sourced from [Stardew_Valley_Wiki](Icons from https://stardewvalleywiki.com/Stardew_Valley_Wiki).
