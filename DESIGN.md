# Rust Bulk Uninstaller Design System

Native Windows desktop utility. Dense, calm, keyboard-first. Color carries state,
not decoration. The Rust constants in `crates/bcu-gui/src/theme.rs` are the
implementation source of truth; this document is the design contract.

## Principles

1. **Native first.** Segoe UI, 26px rows, hairline borders, compact controls.
2. **Density with air.** Tight rows, but every section gets a clear 8/12/16 gap.
3. **Color is state.** Accent marks the primary action, focus, selection, and the
   current wizard step. Success/warning/danger appear only on status.
4. **No decoration without information.** No gradients in UI chrome, no emoji
   icons, no colored-only meaning.
5. **Truncate variable text, never numbers.** Full value lives in a tooltip.

## App icon

`assets/bcu-icon.svg` is the master: dark gear, octagon face, serif `R` on a
transparent background. `assets/make-icon.ps1` rasterizes it with sharp into
`assets/bcu-256.png` (window icon and 22px title bar mark) and the multi-size
`assets/bcu.ico` embedded in both executables. Regenerating needs Node.js and npm.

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

### Title bar

- The in-app top bar is the window title bar; native OS decorations are off.
  Height 40, `surface` fill, 1px hairline bottom border.
- Left: 22px app icon (from `assets/bcu-256.png`), 14px semibold product name,
  hairline separator, then navigation tabs.
- Window controls sit flush right, 46x40 each: Minimize, Maximize/Restore, Close.
  Glyphs are 1px strokes in `text`; hover fills `hover`, pressed fills `pressed`.
  Close hover is `#C42B1C` with a white glyph; this is the only hardcoded chrome
  color outside the theme tokens.
- Drag anywhere on the bar outside interactive controls; double-click toggles
  maximize.
- Resize: 5px hit zones on left, right, bottom, and bottom corners. The top edge
  is reserved for dragging, so it does not resize.
- Right side, left to right: admin state, theme, Rescan, Uninstall, window
  controls.
- `Restart as admin` is a secondary button; elevated state becomes a
  success-toned `Administrator` badge.
- `Uninstall selected (N)` is primary only when N > 0. At zero it is a disabled
  secondary button and the count is omitted.
- Undecorated windows lose the native Snap Layouts hover on the maximize button.

### Navigation tabs

- Flat button, height 26, radius 4, no capsule.
- Current: `accent_soft` fill, `accent_text` semibold text, no border.
- Other: transparent, `text_muted`; hover uses `hover`.
- Applications | Startup. Counts belong in the status bar, not the tab.

### Chips (interactive)

- Capsule, height 24, 12px text, padding 8x3, radius 12.
- Selected: `accent_soft` fill, `accent_text` text, `accent_text` border.
- Unselected: transparent, `border`, `text_muted`.
- Hover: `hover` fill; pressed: `pressed` fill.
- Used for filters only. Every chip has a tooltip. No icon-only chips.
- Filter labels: Hide system, Store apps, Orphaned, Invalid uninstallers,
  Unsigned.
- `Clear filters (N)` is a ghost action shown only when toggles differ from
  defaults; N is the number of differences.

### Badges (status only)

- Capsule, height 18, 11px text, padding 6x2, radius 9.
- Fill is the tone's soft token; border is the tone at ~45% over surface.
- Always include text naming the state. Tooltip adds detail.
- Certificate: Signed / Invalid signature / Unsigned / Unchecked.
- Quiet: Quiet / Maybe quiet / Interactive / Unknown.
- Queue: Succeeded / Running / Failed / Timed out / Skipped / Cancelled /
  Reboot required / Dry run.
- Confidence: Very good / Good / Questionable / Bad.
- Table rows use `status_mark` instead: a 6px tone dot plus 11px tone text, no
  fill or border. Pills are reserved for the inspector, wizard, and modals.
- Color is never the only signal.

### Table

- `TableBuilder` with virtualization. Never render all rows.
- Columns: checkbox, icon, Name, Publisher, Version, Size, Install date, Source,
  Certificate, Quiet. There is no custom-note column; a note is a 4px accent dot
  in the Name cell and lives in the inspector.
- Header and rows 26. Alternating rows use `stripe`; hover uses `hover`.
- Focused row uses `selection` fill. Checked rows add a 2px `accent` bar at the
  left edge. Focus (inspector) is separate from the uninstall checkbox set.
- Header: 11px semibold, muted; active sort uses `text` and an arrow.
- Row text: name 13, publisher/source 12 muted, version/date/size mono 11.5.
- Size right-aligned; all other metrics left-aligned.
- No vertical column grid: the table's noninteractive stroke is cleared inside a
  `ui.scope`; hover still reveals the resize line.
- Version column is sized so numeric versions do not truncate mid-string.
- Resizable columns reset when the available width changes, so the table never
  keeps a wider layout after the window or inspector resizes.
- Below 900px available width (for example, inspector open at 960), Publisher,
  Source, Certificate, and Quiet collapse; the inspector carries those values.
- Checkbox has an accessible label. Icon is decorative; fallback is a neutral
  `sunken` tile with a hairline border and the first alphanumeric character.
- Context menu: Show details, open location, copy command, edit note,
  destructive Uninstall.
- Warnings and notes live in tooltips, not extra rows.

### Inspector

- Docked 280px panel, `surface` fill, left hairline. Opens on row click; Close
  restores the table width.
- Header: 32px icon, truncated name and publisher, ghost Close.
- Tone pills for certificate, quiet, orphan, system.
- Sections: Package (version, size, installed, source, installer, architecture),
  Location, Uninstall (silent or interactive command, registry key), Note.
- Paths, commands, and registry keys use sunken mono blocks, truncated with the
  full value in a tooltip.
- Actions: Open folder, Regedit, Copy command. A full-width primary Uninstall
  ends the panel.
- Scrolls independently; fields and actions never push the table columns.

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
- Right: `F5 rescan · Ctrl+F search` hints in `text_faint`, then the transient
  status with an 8px tone dot. Truncate long status and expose the full message
  in a tooltip. Success/danger decay after 10 seconds.

## Truncation

- Table name, publisher, source, inspector path/command/registry key, startup
  name/command, and leftover display use single-line truncation with a
  full-value tooltip.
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
| Nav tabs | `Button::new(...).selected().fill().stroke(Stroke::NONE).corner_radius(4).min_size(0, 26)` |
| Chips | `Button::new(...).selected().fill().stroke().corner_radius().min_size()` |
| Badges | `Frame` + `Margin` + `CornerRadius` + `Label` + `on_hover_text` |
| Status marks | `ui.horizontal` + 6px `allocate_exact_size` + `painter.circle_filled` + 11px `Label` |
| Table | `egui_extras::TableBuilder`, `body.rows(26.0, filtered.len(), ...)`, `Layout::right_to_left` for Size, `ui.scope` to clear column dividers |
| Inspector | `ui.horizontal_top` + `allocate_ui_with_layout` for the table, `Frame` + `ui.vertical` + `ScrollArea` for the 280px panel |
| Stepper | `ui.allocate_exact_size` + `painter.circle_filled` / `painter.text` |
| Modals | `egui::Modal::new(Id).frame(...).backdrop_color(...).show(ctx, ...)` |
| Notices | `notice(ui, Tone, text)` helper in `ui/mod.rs` |

## Do not

- No CSS, HTML, Tauri, browser tooling, or web fonts.
- No pure black or pure white surfaces in dark mode.
- No emoji as structural icons.
- No accent color on non-interactive decoration.
- No vertical grid lines in the app table; stripes and selection carry the rows.
- No color-only status; no unlabeled checkbox.
- No blocking registry, filesystem, signature, or process calls in `App::ui`.
- No extra dependencies for icons, fonts, or layout.
