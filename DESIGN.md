# BCU-RS Design System

Native Windows desktop utility. Dense, calm, keyboard-first. Color carries state,
not decoration. The Rust constants in `crates/bcu-gui/src/theme.rs` are the
implementation source of truth; this document is the design contract.

## Principles

1. **Native first.** Segoe UI, 26px rows, hairline borders, compact controls.
2. **Density with air.** Tight rows, but every section gets a clear 8/12/16 gap.
3. **Color is state.** Accent marks the primary action, focus, selection, and the
   current wizard step. Success/warning/danger appear only on status.
4. **No decoration without information.** No gradients, no emoji icons, no
   colored-only meaning.
5. **Truncate variable text, never numbers.** Full value lives in a tooltip.

## Color tokens

Three layers: primitive hex values -> semantic tokens (`surface`, `text_muted`,
`accent_text`, ...) -> components (`badge`, `chip`, `button`, `panel`). Components
never use raw hex.

| Token | Light | Dark | Use |
|---|---|---|---|
| `canvas` | `#F3F5F8` | `#12161C` | App background |
| `surface` | `#FFFFFF` | `#1A2029` | Cards, panels, table |
| `raised` | `#FFFFFF` | `#222A35` | Popups, open controls |
| `sunken` | `#EDF1F5` | `#0D1117` | Logs, inputs, status bar |
| `hover` | `#E8EEF6` | `#232C38` | Hover fill |
| `pressed` | `#DDE7F3` | `#2B3543` | Pressed fill |
| `border` | `#DCE2E9` | `#2C3542` | Hairline |
| `border_strong` | `#C6D0DB` | `#3B4757` | Hover/focus border |
| `text` | `#1A2430` | `#E6EAF0` | Primary text |
| `text_muted` | `#4A5563` | `#A8B2C0` | Secondary text |
| `text_faint` | `#626E7C` | `#8A95A4` | Captions, placeholders |
| `accent` | `#0F6CBD` | `#2D6CB5` | Primary fill |
| `accent_hover` | `#0C5AA0` | `#3A7FD0` | Primary hover |
| `accent_text` | `#0B5CAB` | `#8CB8EE` | Links, selected chips |
| `accent_soft` | `#E5F0FB` | `#1B2C42` | Selected/focus fill |
| `selection` | `#D8E7F8` | `#24405F` | Table selection |
| `focus` | `#0F6CBD` | `#6CB0FF` | Keyboard focus ring |
| `success` / soft | `#1E7A3C` / `#E6F4EA` | `#7CC495` / `#163023` | Signed, quiet, succeeded |
| `warning` / soft | `#8A5A00` / `#FFF4D6` | `#E2B45E` / `#33280F` | Unsigned, review, reboot |
| `danger` / soft | `#B42318` / `#FDE7E5` | `#EF9A9A` / `#3A1D1D` | Failed, destructive |
| `stripe` | `#F7F9FB` | `#1E252F` | Alternating table row |

Measured contrast:

- Light text 15.68:1 on surface, 14.36:1 on canvas; muted 7.58/6.94; faint
  5.20/4.76; accent text 6.70; white on accent 5.38.
- Dark text 13.56:1 on surface, 15.03:1 on canvas; muted 7.64/8.46; faint
  5.39/5.98; accent text 7.96; white on accent 5.35.
- Status text on its soft fill: light 4.74 (success), 5.41 (warning), 5.55
  (danger); dark 6.88, 7.53, 7.11.
- Hairline borders are intentionally low contrast (~1.3:1) and never carry
  state alone. Focus, selection, and fill do.

## Typography

One family: **Segoe UI**. Semibold: **Segoe UI Semibold**. Mono:
**Cascadia Mono**, falling back to **Consolas**. Bundled egui fonts remain the
tail of every family so non-Latin glyphs never disappear.

| Role | Size | Family |
|---|---|---|
| App brand | 14 | Segoe UI Semibold |
| Page title / modal title | 16 | Segoe UI Semibold |
| Section title | 13 | Segoe UI Semibold |
| Body | 13 | Segoe UI |
| Secondary / metadata | 12 | Segoe UI |
| Caption / status bar | 11 | Segoe UI |
| Table header | 11 | Segoe UI Semibold |
| Monospace (paths, versions, dates, sizes, logs) | 11.5 | Cascadia Mono / Consolas |
| Done statistic | 18 | Segoe UI Semibold |

Rules:

- Headers never wrap in tables. Body text in cards may wrap.
- Version, install date, size, and startup command use mono.
- Size is right-aligned. Dates and versions stay left-aligned.
- Numeric strings never truncate in the middle.

## Spacing and shape

- Base rhythm: `2, 4, 6, 8, 10, 12, 16, 24`.
- Panel padding: `12x8`. Card padding: `12`. Modal padding: `16`.
- Section gap: `8`; group gap: `12`; page gap: `16`.
- Radii: `3` icon fallback, `4` buttons/inputs/notices, `6` cards, `8` modals,
  pill (`9`+) badges and chips.
- Heights: top bar `~40`, filter toolbar minimum `36` and natural height,
  buttons `26`, chips `24`, badges `18`, table header and rows `26`, status bar
  `26`.
- The filter toolbar wraps; it must grow at 960x600 and 150% DPI, never clip.

## Components

### Buttons

- **Primary:** accent fill, white text, radius 4. One per view region (Uninstall,
  Start, Clean, Save, Close).
- **Secondary:** surface fill, hairline border, text color. Rescan, Back, Skip,
  Select safe, Refresh.
- **Ghost:** no fill, no border, muted text. Cancel, Clear, Close.
- **Danger:** danger-soft fill, danger text, danger border. Abort, End processes,
  Delete startup entry, Cleanup confirm.
- Disabled: reduced text contrast, no hover, no action. Never accent-filled.
- Minimum height 26; tooltip carries the shortcut when one exists.

### Chips (interactive)

- Capsule, height 24, 12px text, padding 8x3, radius 12.
- Selected: `accent_soft` fill, `accent_text` text, `accent_text` border.
- Unselected: transparent, `border`, `text_muted`.
- Hover: `hover` fill; pressed: `pressed` fill.
- Used for tabs and filters. Every chip has a tooltip. No icon-only chips.
- Filter labels: Hide system, Store apps, Orphaned, Invalid uninstallers,
  Unsigned. Reset appears only when filters differ from defaults.

### Badges (status only)

- Capsule, height 18, 11px text, padding 6x2, radius 9.
- Fill is the tone's soft token; border is the tone at ~45% over surface.
- Always include text naming the state. Tooltip adds detail.
- Certificate: Signed / Invalid signature / Unsigned / Unchecked.
- Quiet: Quiet / Maybe quiet / Interactive / Unknown.
- Queue: Succeeded / Running / Failed / Timed out / Skipped / Cancelled /
  Reboot required / Dry run.
- Confidence: Very good / Good / Questionable / Bad.
- Color is never the only signal.

### Table

- `TableBuilder` with virtualization. Never render all rows.
- Header and rows 26. Alternating rows use `stripe`; hover uses `hover`.
- Header: 11px semibold, muted; active sort uses `text` and an arrow.
- Row text: name 13, publisher/source 12 muted, version/date/size mono 11.5.
- Size right-aligned; all other metrics left-aligned.
- Checkbox has an accessible label. Icon is decorative; fallback is an initial.
- Context menu groups: open location -> copy command -> edit note -> destructive.
- Warnings and notes live in tooltips, not extra rows.

### Cards, notices, warnings

- Card: `surface`, 1px `border`, radius 6, padding 12.
- Notice: tone-soft fill, radius 4, padding 10x7, 12px text.
- Warnings: warning-soft card with a collapsed summary, expanded lines 12px.
- Avoid card-inside-card nesting beyond one level.

### Wizard

- Four steps: Review, Options, Progress, Leftovers. Done is a result state, not a
  fifth step.
- Stepper: 20px numbered circles. Complete = accent-soft, current = accent fill,
  upcoming = surface. Connector hairline. Labels 12px.
- Content max width 980. One card per logical group.
- Footers right-aligned: primary far right, secondary next, ghost last.
- Review rows: name + metadata + warnings, Remove right-aligned.
- Options: two cards, Uninstall behavior and Safety, each row a checkbox plus a
  11px muted explanation.
- Progress: fraction, progress bar, Abort and Skip, live log in a sunken
  monospace card, results grid with status badges.
- Leftovers: confidence groups, Select safe / Clear, size right-aligned,
  manual-review badge, Clean action. Empty state is a success notice.
- Done: 18px stat values with 11px labels, then details and Close.
- Consent: modal, process list, explicit destructive actions. Esc/backdrop do not
  dismiss it.

### Modals

- Use `egui::Modal` with a scrim (`black` alpha 120-140).
- Surface frame, 1px border, radius 8, padding 16, max width 420-460.
- Title 16 semibold, body 12-13, field labels 12.
- Note editor: autofocus, Ctrl+Enter saves, Esc cancels, 6-row multiline.
- Delete confirm: Cancel ghost, Delete danger.
- While any modal is open, global shortcuts are suppressed.

### Status bar

- Sunken fill, top hairline, 26 high, 11px.
- Left: shown/total, selected count and size, scanning spinner.
- Right: transient status with an 8px tone dot; truncate long text and expose the
  full message in a tooltip. Success/danger decay after 10 seconds.

## Truncation

- Table name, publisher, source, note, startup name/command, and leftover
  display use single-line truncation with a full-value tooltip.
- Fixed columns (version, date, size) never truncate mid-number.
- Modal body and warning text wrap.
- Logs scroll; do not wrap long paths into unreadable columns.
- Empty values use an em dash in `text_faint`, not blank cells.

## Accessibility

- Keyboard: Ctrl+F search, F5 rescan, Ctrl+A select all filtered, Delete
  uninstall. Suppressed during modals.
- Focus ring: `focus` token, 1px, visible in both themes.
- Every checkbox has an AccessKit label; decorative icons stay unlabeled.
- Text contrast >= 4.5:1; focus/non-text >= 3:1. See measured values above.
- Status is always text + tone, never tone alone.
- Buttons and chips keep a 24-26px hit height; table rows keep 26.
- Empty, loading, warning, and error states are explicit.

## egui 0.35 mapping

| Design | egui |
|---|---|
| Fonts | `FontDefinitions` + `FontData::from_owned`, `FontFamily::Name("semibold")`, `Context::set_fonts` |
| Color/theme | `Visuals`, `WidgetVisuals`, `Selection`, `Stroke`, `CornerRadius`, `Shadow` |
| Surfaces | `Frame::new().fill().stroke().corner_radius().inner_margin()` |
| Chips | `Button::new(...).selected().fill().stroke().corner_radius().min_size()` |
| Badges | `Frame` + `Margin` + `CornerRadius` + `Label` + `on_hover_text` |
| Table | `egui_extras::TableBuilder`, `body.rows(26.0, filtered.len(), ...)`, `Layout::right_to_left` for Size |
| Stepper | `ui.allocate_exact_size` + `painter.circle_filled` / `painter.text` |
| Modals | `egui::Modal::new(Id).frame(...).backdrop_color(...).show(ctx, ...)` |
| Notices | `notice(ui, Tone, text)` helper in `ui/mod.rs` |

## Do not

- No CSS, HTML, Tauri, browser tooling, or web fonts.
- No pure black or pure white surfaces in dark mode.
- No emoji as structural icons.
- No accent color on non-interactive decoration.
- No color-only status; no unlabeled checkbox.
- No blocking registry, filesystem, signature, or process calls in `App::ui`.
- No extra dependencies for icons, fonts, or layout.
