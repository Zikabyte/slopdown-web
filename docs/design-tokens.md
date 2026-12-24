# slopdown Design Tokens

Visual reference extracted directly from the `slopdown` CLI source (`internal/ui/`, `internal/card/`, `internal/blockfont/`, `internal/logos/`, and `docs/`). All web styling should derive from these tokens so the site feels like the terminal slideshow brought to the browser.

---

## 1. Core Identity & Shell Chrome

The CLI wraps its brand in a dark Matrix-green terminal aesthetic (Welcome slide, Outro slide, and Share Card window), while individual sections/slides shift into their own high-contrast dark palettes.

| Token | Hex | Usage |
| :--- | :--- | :--- |
| `--card-backdrop` | `#141414` | Outer canvas behind the terminal window |
| `--term-bg` | `#030A05` | Share card terminal window body |
| `--term-bar` | `#06180B` | Terminal window title bar |
| `--term-border` | `#14572A` | Terminal window border & divider (`1.5px–2px`, `16px` radius) |
| `--term-accent` | `#00FF41` | Prompt `$`, active cursor `█`, slogan, `[ OK ]`, active dot |
| `--term-fg` | `#FFFFFF` | Primary text inside the share card (`#B6FFC4` in Welcome/Outro TUI) |
| `--term-muted` | `#9A9A9A` | Quiet captions, window title (`slopdown — ~/2026`), shell comments |
| `--term-dot-red` | `#FF5C6C` | Close window dot & missing-agent `✗` |
| `--term-dot-yellow` | `#FFC857` | Minimize window dot |
| `--term-dot-green` | `#00FF41` | Maximize window dot |
| `--wordmark-top` | `#B6FFC4` | Wordmark vertical gradient top (`#7BFF9A` in `logo.svg` for light-bg legibility) |
| `--wordmark-bottom` | `#00C62E` | Wordmark vertical gradient bottom (`#00B82B` in `logo.svg`) |
| `--wordmark-shadow` | `#0B6B24` | Drop shadow offset 1 cell right & down (`#053A14` on card, `#0B5A22` in `logo.svg`) |

### Subtle Atmospheric Effects (from `internal/card/draw.go`)

- **Radial glow**: soft ambient spotlight centered behind hero/gauge (`accent` at `13%` opacity fading to `0%`).
- **CRT scanlines**: `1px` dark horizontal lines every `4px`, `rgba(0, 0, 0, 0.07)`.

---

## 2. Per-Slide Palettes

Every slide in `internal/ui/slide_*.go` defines a four-color `Palette{ BG, FG, Dim, Accent }` plus slide-specific accents. Web sections can borrow these palettes so each section has its own identity while staying cohesive.

| Slide | `BG` | `FG` | `Dim` | `Accent` | Extra Colors |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **0. Welcome / 10. Outro** | `#000A03` | `#B6FFC4` | `#2E8B45` | `#00FF41` | Rain head `#E6FFEA`, trail `#00FF41 -> #06400F`, badge `#7CFF9C`, error `#FF5C6C` |
| **1. Hours** | `#14110F` | `#E8DCC8` | `#8A7A62` | `#F5A623` | Deep sand `#E8590C`, glass `#B8860B` |
| **2. Heatmap** | `#0D1117` | `#E6EDF3` | `#7D8590` | `#39D353` | Levels 0–4: `#21262D`, `#0E4429`, `#006D32`, `#26A641`, `#39D353`; flash `#E6EDF3` |
| **3. Podium** | `#0B1026` | `#EAE6D8` | `#7F86A8` | `#F5C542` | Silver `#C0C7D6`, Bronze `#CD7F32` |
| **4. Language** | `10% C + 90% #000` | `#EDEDED` | `50% FG/BG` | Dynamic `C` | TypeScript `#3178C6`, Go `#00ADD8`, Python `#4B8BBE`, JS `#F1E05A`, Rust `#DEA584`, fallback `#39D353` |
| **5. Water** | `#04121F` | `#E3F4FF` | `#5F8CA8` | `#3DB8FF` | Surface `#8FE0FF`, deep `#0B5FA8`, bubble `#CFF1FF`, digit gradient `#9BE3FF -> #1E90E8` |
| **6. Words** | `#170A1D` | `#F4E6CC` | `#A58BA9` | `#FF2D95` | Drop shadow `#6B2A5E` |
| **7. Night** | `#0A0720` | `#E4E0FF` | `#6A6699` | `#B8A8FF` | Moon `#F4EFD0`, peak hour `#FFE9A8`, day bar `#4B5596`, stars `#C9C6F2` |
| **8. Receipt** | `#0E0C09` | `#EDE3C6` | `#9A907A` | `#FFC857` | Paper surface `#27211A` |
| **9. Slop Index** | `#130A1C` | `#F3E9FF` | `#8A7A9E` | Score-mapped | 5-stop gauge: `#3DDC84 -> #FFD23F -> #FF8A3D -> #FF3B3B -> #FF2E88`; track `#4A3D63` (`#12401F` on card) |

### Agent & Counter Sprite Colors

- **Claude Code mascot (custom pixel art)**: body `#D97757`, eyes `#1B0F0A`
- **Codex terminal icon (custom pixel art)**: `#6C82F5`
- **Other / unknown**: `#8A7A9E`
- **Receipt counter icons**: AI apologies `#FFC857`, thank-yous `#FF4D6D`, ALL CAPS `#FF8A3D`

---

## 3. Typography & Alignment

- **Font family**: `JetBrains Mono` (SIL OFL), self-hosted from `public/fonts/`:
  - `400` Regular (`JetBrainsMono-Regular.ttf`)
  - `700` Bold (`JetBrainsMono-Bold.ttf`)
  - `800` ExtraBold (`JetBrainsMono-ExtraBold.ttf`, used for verdict titles)
- **Block display glyphs** (`internal/blockfont/blockfont.go`):
  - `5×5` cell grid per character, `1` cell gap between glyphs.
  - Each terminal cell has a `1:2` width-to-height aspect ratio (`u` wide × `2u` tall).
  - Corner-cut block letters for `SLOPDOWN` (`48` cells wide including 1-cell shadow).
- **Hierarchy & case**:
  - **Slide / section titles**: ALL CAPS, bold, accent color, centered (e.g. `YOUR ACTIVITY THIS YEAR`, `HOURS SPENT WITH AI THIS YEAR`). Spaced capitals used for hero callouts (`T Y P E S C R I P T`, `S T A Y   T U N E D`).
  - **Numbers & estimates**: Always prefix rough estimates with `~` (e.g. `~250 h`, `~6.6 L`).
  - **Prompt lines**: `$` in bold accent `#00FF41`, command in primary foreground, trailing block cursor `█` in `#00FF41`.
  - **Comments / footnotes**: Dim/muted text, optionally prefixed with `#` (shell comment style) or `>` (prompt hint).
  - **Alignment**: Slides are vertically and horizontally centered inside a framed viewport; inside boxes/cards, labels and values are left-aligned with pixel art anchored on the upper right, and tabular columns align cleanly.

---

## 4. Borders, Boxes & Glyphs

The CLI intentionally encodes structure in Unicode characters so it remains legible even without color (`NO_COLOR`).

- **Labeled rounded terminal box** (Welcome agents box, Outro share box, Share card tiles):
  - TUI: `╭─ Title ──────╮`, `│`, `╰──────────────╯` (border in `Dim`, title in bold `FG`).
  - Card / Web CSS equivalent: `1.5px` rounded border (`8px` radius) tinted to `accent` at `60%` opacity, with an uppercase monospace label positioned over the top border using a solid `BG` cutout.
- **Double-line frames** (Hourglass caps, Podium pillars): `╔═══╗`, `║`, `╚═══╝`.
- **Heavy / dashed rules**: `━━━` (podium floor, word runner-up dividers), `╌╌╌` (receipt rules), `┏━━━┓` / `┗━━━┛` (tilted rubber stamp).
- **Receipt torn edges**: alternating half-blocks `▀▄▀▄▀▄`.
- **Progress bars & meters**:
  - Filled / empty: `█` vs `░`
  - 8-level vertical bars / waves: `▁▂▃▄▅▆▇█`
  - Heatmap 5-level scale: `· ░ ▒ ▓ █`
  - Slide footer progress dots: active `●` (accent), inactive `•` (muted), paired with right-aligned key hint `←/→ move · q quit`.
- **Status & checklist glyphs**: `[ OK ]` (brackets dim, `OK` bold `#00FF41`), `✓` (`#00FF41`), `✗` (`#FF5C6C`), spinner `|/-\`, pixel half/quarter blocks `▀▄█▌▐▛▜▘▝`.

---

## 5. Spacing & Layout Rhythm

- **Terminal cell unit (`u`)**: Everything in `internal/card/layout.go` scales from one cell width `u` (height `2u`).
- **Minimum TUI canvas**: `64×21` cells (`footerH = 2` rows reserved at the bottom so dots never touch the edge).
- **Tile grid rhythm** (Share card):
  - Consistent internal padding (`~18%` of tile height), `14px–18px` gap between tiles.
  - Asymmetric Bento-like rows: 2-up tiles, full-width heatmap tile, 2-up tiles, split `42% / 58%` bottom row (Language + Other stats).
- **No-jump layout**: Animated commentary and counters reserve fixed space before revealing so nothing shifts when text finishes typing (zero CLS on the web).

---

## 6. Motion & Animation Feel

All animations in `internal/ui/` are deterministic, brisk, and skippable (`30 fps` tick, cubic ease-out `1 - (1 - t)^3`).

- **Duration range**: `1.8s – 3.4s` per full slide sequence; sub-steps (typing, bar fill, counter tick) resolve in `0.2s – 0.6s`.
- **Signature motifs**:
  1. **Matrix digital rain** (`01ABCDEF23456789:<>=+*#$%&@`) that fades out cleanly as boot text types in.
  2. **Noise-to-text decode** (left-to-right scramble resolving into `SLOPDOWN` wordmark or verdict title).
  3. **In-place typewriter** with blinking block cursor `█` (text is positioned at its final centered X coordinate so lines never shift sideways while typing).
  4. **Synced counters + visuals**: numbers count up using `easeOutCubic` alongside filling bars, sweeping heatmap columns (with a white leading flash), draining sand, or an arcing gauge.
  5. **Spinner-to-check reveal**: agent items briefly spin (`|/-\`) before resolving to `✓` + count.
- **Reduced motion (`prefers-reduced-motion: reduce`)**: mirrors `--no-animation` (`T = 1.0`), rendering every section immediately in its finished state with static cursors and no rain/scramble loops.
