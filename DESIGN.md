# Rust Bulk Uninstaller — Design System

Native Windows utility for bulk software removal. The interface is dense, calm, and keyboard-first: a working tool, not a showcase. Win11 Fluent restraint sets the tone — quiet surfaces, hairline separations, and color reserved for state.

`crates/rbu-gui/src/theme.rs` is the implementation source of truth for tokens. This document is the contract: components follow these rules unless a deliberate, documented exception is added here.

## Principles

1. **Native first.** Segoe UI, 34px table rows, hairline borders, compact controls, standard Windows keyboard behavior. No web styling, web fonts, or browser tooling.
2. **Density with air.** Rows stay tight, but every section gets a clear 8/12/16 gap. Borders separate; whitespace groups.
3. **Color is state.** Accent marks primary action, focus, selection, and the current wizard step. Success, warning, and danger appear only on status. Neutral values stay neutral.
4. **No decoration without information.** No gradients in UI chrome, no emoji icons, no color-only meaning. Dividers, icons, and badges must earn their pixels.
5. **Truncate variable text, never numbers.** Names, paths, commands, and messages truncate with a full-value tooltip. Version, size, and date strings never truncate mid-value.

## App icon

- Master art: `assets/rbu-icon.svg` (transparent outside the octagon).
- Generator: `assets/make-icon.ps1` produces `assets/rbu-512.png`, `assets/rbu-256.png`, `assets/rbu-64.png`, and `assets/rbu.ico` (16–256px multi-resolution).
- The title bar renders the 20px PNG; the inspector renders it at 36px. The executable icon comes from the ICO.

## Color tokens

All values are defined in `theme.rs`. Structural hairlines, dividers, and panel lines are opaque `Color32::from_rgb`; only overlays and washes stay translucent.

| Token | Light | Dark | Use |
|---|---|---|---|
| `canvas` | `#F3F5F8` | `#11151B` | app background, title bar, table gutter |
| `surface` | `#FFFFFF` | `#181E27` | elevated cards, panels, menus |
| `surface_subtle` | `#F8FAFC` | `#1E2531` | table header band, neutral pill fill |
| `raised` | `#FFFFFF` | `#242C39` | popups, active segment, open controls |
| `sunken` | `#EAEEF4` | `#0E1218` | status bar, segmented track, keycaps |
| `well` | `#F4F6FA` | `#12171E` | recessed mono blocks, treemap strip well |
| `input_bg` | `#FFFFFF` | `#151A22` | search field fill |
| `hover` | `#F1F5FA` | `#212936` | opaque hover fallback for rows/controls |
| `pressed` | `#E6EDF6` | `#293342` | opaque pressed fallback |
| `selection` | `#E8F2FD` | `#1D334E` | selected table rows |
| `border` | `#DDE3EC` | `#293241` | card/input hairline, row dividers |
| `border_strong` | `#C2CCDA` | `#3A4659` | hovered control border, active stroke |
| `divider` | `#EBEFF5` | `#222A36` | table row lines, bar separators (opaque) |
| `control_border` | `#7C899B` | `#5B6B82` | 3:1 control outline (checkboxes, inputs) |
| `control_border_hover` | `#566376` | `#7A8BA3` | hovered control outline |
| `text` | `#18212D` | `#E9EDF3` | primary text |
| `text_muted` | `#495565` | `#AFB9C8` | secondary text, inactive controls |
| `text_faint` | `#606D7E` | `#97A2B3` | hints, neutral status, captions, empty-cell em dashes |
| `accent` | `#0F6CBD` | `#2266C6` | primary fill, current wizard step |
| `accent_hover` | `#0C5CA3` | `#2A72D6` | primary hover |
| `accent_pressed` | `#0A4E8B` | `#1A56AC` | primary pressed |
| `accent_text` | `#0B5CAB` | `#80B7FF` | accent text on light surfaces |
| `accent_soft` | `#E8F2FC` | `#192D47` | accent wash for toned chips/badges |
| `accent_border` | `#ADCFF0` | `#366096` | 1px border on accent chips/badges |
| `accent_tint` | `rgba(15,108,189,28)` | `rgba(34,102,198,56)` | translucent accent wash |
| `focus` | `#0F6CBD` | `#6BADFF` | keyboard focus stroke |
| `chip_on_bg` | `#FFFFFF` | `#232C39` | active neutral toggle fill |
| `chip_on_border` | `#828D9D` | `#68768A` | active neutral toggle border |
| `success` / `success_soft` / `success_border` | `#1A763A` / `#E8F5EC` / `#AFDCBE` | `#6ECC90` / `#152F22` / `#285C41` | signed, quiet, complete |
| `warning` / `warning_soft` / `warning_border` | `#8A5600` / `#FEF3DA` / `#EDCB86` | `#EBB95C` / `#352911` / `#684E1E` | unsigned, maybe quiet, orphaned |
| `danger` / `danger_soft` / `danger_border` | `#B42318` / `#FDE9E7` / `#F2B8B3` | `#F48787` / `#3D1C1F` / `#763338` | invalid, failed, destructive |
| `stripe` | `#F8FAFC` | `#1E2531` | legacy faint fill. The app table never zebra-stripes. |

### Measured contrast

Text on surfaces, both themes (computed from the tokens above):

| Pair | Light | Dark |
|---|---|---|
| `text` on surface / canvas | 16.23 / 14.86 | 14.25 / 15.58 |
| `text_muted` on surface / canvas | 7.58 / 6.94 | 8.45 / 9.24 |
| `text_faint` on surface / canvas | 5.27 / 4.82 | 6.49 / 7.09 |
| `text_faint` on sunken / well | 4.52 / 4.87 | 7.27 / 6.97 |
| `accent_text` on surface | 6.70 | 8.08 |
| white on `accent` / `accent_hover` | 5.38 / 6.83 | 5.55 / 4.69 |
| `focus` on canvas | 4.93 | 7.89 |
| `control_border` on surface / canvas | 3.55 / 3.25 | 3.09 / 3.37 |

Status text on its opaque soft fill: Light success 5.06, warning 5.58, danger 5.63; Dark success 7.32, warning 7.87, danger 6.26.

Category pills (`PillTone`), text on its own fill: Quiet 6.51 light / 9.47 dark; Accent 5.92 light / 6.72 dark. Disabled startup rows keep `text_muted` on `hover`/`pressed` (6.92/6.43 light, 7.38/6.44 dark) and on `sunken` for the neutral tile.

Icon fallback pairs are all at least 6.92:1. Hairlines are intentionally about 1.3:1 and are never the only signal; control outlines carry the 3:1 requirement instead.

### Icon fallback palette

Deterministic 8-color pairs selected by FNV-1a hash of the display name. No border; 6px rounded square. Real extracted icons always replace the fallback and are not tinted.

| # | Light background / letter | Dark background / letter |
|---|---|---|
| 0 | `#E3EEFA` / `#1D4E7A` | `#1E344A` / `#A8CDEF` |
| 1 | `#E0F1EE` / `#14584F` | `#183A36` / `#8FD4C8` |
| 2 | `#E6F2E2` / `#2C5B22` | `#233A24` / `#A8D2A1` |
| 3 | `#F7EEDC` / `#6B4A10` | `#3A2F1B` / `#E2C48E` |
| 4 | `#F8E7E9` / `#7A2F3B` | `#3D2429` / `#EBA6AF` |
| 5 | `#EDE8F7` / `#4A3A78` | `#2E2745` / `#C1B2E8` |
| 6 | `#E8EDF4` / `#33465C` | `#232F3D` / `#AEC2D8` |
| 7 | `#F2ECE3` / `#5A4A33` | `#332C23` / `#D6C3A5` |

### Treemap tints

Each category is a background / border / foreground triple. Tiles use the border for a 1px inside stroke, so the fill never touches the well edge.

| Category | Light bg / border / fg | Dark bg / border / fg |
|---|---|---|
| Registry | `#DEECFB` / `#B0CEEE` / `#164470` | `#1C324A` / `#2E4E70` / `#AED2F4` |
| MSI | `#DAF0EC` / `#A6D2CA` / `#105249` | `#163836` / `#265854` / `#94D8CE` |
| Store | `#E1F1DE` / `#B2D4AC` / `#24541C` | `#1F3824` / `#32583A` / `#AAD6A5` |
| Games | `#F8ECD6` / `#DEC292` / `#68440A` | `#3A2E18` / `#5C4A28` / `#E8C88E` |
| PkgMgr | `#EAE4F8` / `#C4B8E2` / `#443474` | `#2C2544` / `#483C6C` / `#C6B8EE` |
| Orphaned | `#F9E5E8` / `#E2B4BC` / `#7A2634` | `#3E2228` / `#623640` / `#EEAAB2` |
| Other | `#EAEEF4` / `#C6CEDA` / `#344356` | `#222A36` / `#384456` / `#B0BED0` |

## Typography

- Families: Segoe UI, Segoe UI Semibold, Cascadia Mono with Consolas fallback. Bundled egui fonts tail every family for non-Latin coverage.
- Sizes:
  - brand: 13.5 semibold
  - page/modal title: 16 semibold
  - section title: 13 semibold
  - body: 13
  - secondary: 12
  - table name: 12.5 semibold
  - caption/status/table header: 11–11.5
  - mono (paths, versions, dates, sizes, logs, commands): 11.5 (10.5 inside mono blocks)
  - done statistic: 18 semibold
  - search keycap hint: 10 faint
- Headers never wrap. Version, install date, size, and startup command use the mono face.
- Size is right-aligned with an 18px gutter. Dates and versions are left-aligned. Numeric strings never truncate mid-string.
- Truncated variable text always exposes the full value in a tooltip.

## Spacing and shape

- Rhythm: 2, 4, 6, 8, 10, 12, 16, 24.
- Panel padding: 12 x 8. Card padding: 12–14. Modal padding: 16.
- Section gap: 8. Group gap: 12. Page gap: 16.
- Corner radii:
  - 6: fallback app icon
  - 4: checkboxes, segments, orphan pills, small controls
  - 6: buttons, inputs, mono blocks, segmented track, notices
  - 8: feature cards (table, startup, inspector, footprint), modals
  - 9: badges, category pills, neutral pills
  - 13: command-bar chips
- Heights:
  - title bar: 42
  - command/filter bar: search 28, buttons 28, chips 26
  - nav tabs: 28
  - badges: 20; orphan inline pill: 17
  - table header: 32; table rows: 34, flush (`item_spacing.y = 0`)
  - inspector: icon 36, close 26, CTA 30
  - treemap strip: 64
  - status bar: 26
- The command bar must wrap at 960 x 600 and at 150% DPI without clipping.

## Layering

Three elevations, one meaning each:

1. **Canvas** (`canvas`): the app background, title bar strip, and gutters around cards. Panels never paint a stroke; they end with an opaque 1px `border` hairline.
2. **Card** (`surface`, 1px `border`, radius 8): the table, Startup table, inspector, Disk Footprint, and empty states. Cards are the only filled rectangles inside the workspace.
3. **Well** (`well` or `surface_subtle`, 1px `border`, radius 6): recessed content *inside* a card — the treemap strip, mono blocks, and the table header band. A well never sits directly on the canvas.

## Components

### Buttons

All buttons are 28px high, radius 6, horizontal padding 10 x 4. Hover and pressed states are state-driven; no static fill or outline should freeze them. Every button, chip, segment, nav tab, and sort header paints the 1.5px `focus` ring when `response.has_focus()` — `egui` draws no focus indicator of its own, and `ui::focus_ring` is the one helper that does it.

- **Primary.** Accent fill, white 13px text. Hover `accent_hover`; pressed `accent_pressed`. One per view region (Uninstall, Start, Clean, Save, Close).
- **Primary disabled.** Sunken fill, faint text, no border, no hover, pointer input blocked. Use `ui.add_enabled_ui(enabled, ...)` so AccessKit reports disabled.
- **Secondary.** Surface fill with an opaque 1px `control_border` hairline. Hover `hover` fill and `control_border_hover`; pressed `pressed` fill and `control_border_hover`. `control_border` is the token that clears the 3:1 non-text requirement; a hairline `border` composites to 1.19:1 and reads as a ghost button. Used for Back, Skip, Select safe, Open folder, Regedit, Copy cmd, Rescan.
- **Ghost.** Transparent, no stroke, muted 13px text. Hover `overlay_hover`; pressed `overlay_pressed`. Used for Cancel, Clear, Close, theme trigger, admin control, and low-emphasis actions.
- **Danger.** Translucent danger tint (alpha 28 idle, 36 hover, 44 pressed), danger text, no heavy border. The tint stops at 44 because the danger label drops under 4.5:1 on the light canvas above it.
- **Danger ghost.** Transparent row action with muted text at rest. Hover and press switch the text to danger and add a danger tint (alpha 22 hover, 26 pressed); it can sit on a selected startup row, where a heavier tint would push the label under 4.5:1. Used for startup row Delete.
- Disabled secondary/ghost buttons use sunken or transparent fill, faint text, and never accent fill.
- Shortcut hints live in tooltips, not in button labels.

### Title bar

- The in-app top bar is the window title bar. Native decorations are off.
- 42px high, `canvas` fill, no frame stroke. An opaque 1px `border` hairline is painted at `bottom - 0.5`; nothing overlaps the window edge.
- Everything (icon, brand, tabs, tools, right controls) lives in one `left_to_right` row pinned to `BAR_HEIGHT`, so they share one exact vertical centerline. Rescan and Uninstall are no longer here.
- Left group: 20px app icon, 8px gap, `RBU` 13.5 semibold, then `Rust Bulk Uninstaller` 12 muted at full/compact densities, then the version label (11 mono faint) at full density only. A 1 x 16px `border` rule and 10px gaps separate the brand from navigation.
- Brand densities: full (1180px and wider) shows name + version; compact (1080–1180px) drops the version; tight (below 1080px) shows the monogram with the full name in its tooltip.
- Right group, left to right: admin state, theme trigger, update pill, window controls. 8px between controls.
- `Restart as admin` is a ghost control with a 12px painter-drawn shield before the label. When elevated it becomes a 22px success pill: `success_soft` fill, 1px `success_border`, 11.5px semibold `success` text, 6px dot, radius 11.
- The theme trigger is a compact ghost menu (radius 6, 28px high): a painter-drawn sun/moon/auto glyph, the current theme name in 12px muted, and a 6x3 chevron. No 82px combo box and no visible idle border. It opens `egui::Popup::menu`.
- Window controls stay flush right at 46 x 42 with 1px glyphs, a 1.5px `focus` ring when focused, and a caption glyph drawn at 1px. Hover uses `hover`; pressed uses `pressed`; Close hover is `#C42B1C` with a white glyph and Close pressed is `#AC1E12`. Those two reds are the only hardcoded chrome colors. The Restore inner square fills with `canvas`, not `surface`.
- Drag anywhere outside the controls; double-click maximizes. The middle stretch stays draggable for window movement. Resize zones are 5px on left, right, and bottom, plus bottom corners. The top edge is reserved for dragging.

### Navigation

- Applications | Startup | Hidden is a flat underline tab triple, 28px high, radius 4 on the hover fill, vertically centered in the 42px bar.
- Idle: transparent, `text_muted` 12.5px. Hover: `overlay_hover` fill.
- Selected: transparent fill, `text` 12.5px semibold, 2px `accent` underline inset 8px from each side.
- No capsule, no static outline, no accent-soft block.
- Counts live in the status bar. One exception: the Hidden tab appends ` · N` in the same 12.5px weight when at least one app is hidden. It is never a pill and never carries a tone.

### Command and filter bar

- Applications only: one bar directly on the canvas above the table card. It is not a card and has no outer stroke.
- **Wrap rule.** One row only while `available_width >= 1240`. When `Clear` or `Clear filters (N)` is visible, one row requires `>= 1320`; below that the bar wraps to two rows so reset actions can never collide with the right-hand commands.
- Row 1 (and the only row when wide): search field, optional `Clear`, neutral toggles, a 1 x 16px `border` rule, toned exception filters, optional `Clear filters (N)`. Right-aligned: `Rescan` secondary and `Uninstall selected (N)` primary, both 28px.
- Row 2 (wrapped): the filter chips, including `Clear filters (N)`.
- Search field:
  - Width 300 when at least 760px is available, otherwise 240; 28px high.
  - `input_bg` fill, radius 6, left inset 26, right inset 10.
  - Explicit 1px border: `control_border` idle, `control_border_hover` hovered, 1.5px `focus` focused. `input_bg` is 1.11:1 against `canvas`, so the outline is the only boundary the field has.
  - Painted 1.4px magnifier circle and handle at the left. Faint when idle, accent when focused.
  - When empty and unfocused, paint a `Ctrl+F` keycap hint at the right: 10px faint text, 16px high, `sunken` fill, 1px `border`, radius 3.
  - Ctrl+F focuses the field on every tab.
- Filter chips split into two families:
  - Neutral toggles (`Hide system`, `Store apps`, `Orphaned`) use `neutral_toggle_chip`.
  - Exception filters (`Invalid uninstallers`, `Unsigned`) use toned chips, accent and warning respectively.
  - Every chip has a tooltip. No icon-only chips.
- `Clear filters (N)` is a ghost button and appears only when toggles differ from defaults.
- `Clear` is a ghost button and appears only when the search query is non-empty.
- The bar never clips at 960px; the right-hand commands stay visible in every layout.

### Chips

- **Neutral toggle** (`neutral_toggle_chip`): 26px high, radius 13, 12px text.
  - Inactive: transparent fill, 1px `border`, `text_muted` label.
  - Active: `chip_on_bg` fill, 1px `chip_on_border`, an 8px painted checkmark in `text_muted`, and a 12px semibold `text` label.
  - Hover raises the border to `control_border_hover`.
- **Toned** (`chip_toned`, with `chip` delegating to accent): 26px high, radius 13.
  - Inactive: transparent fill, 1px `border`, `text_muted` 12px label.
  - Active: `tone_soft` fill, 1px `tone_border`, `tone_color` 12px semibold label.
  - Tones map to `accent_border`, `warning_border`, and so on; neutral falls back to `border_strong`.
- Selected state is exposed to AccessKit.
- Chips filter only. They never carry navigation or destructive actions.

### Badges and status cells

- Pill: 20px high, 11px semibold text, 8px horizontal padding, radius 9. Painted with an explicit height, not a `Frame`: a frame grows its content rect to the whole cell in a centered layout.
- Toned badge: opaque `tone_soft` fill, 1px `tone_border` stroke, `tone_color` text. Always names the state; the tooltip carries the detail.
- Neutral badge becomes plain 11px `text_faint` text — no pill, no dot.
- Color is never the only signal. Every badge or status cell keeps its text label.
- **Exception-only rule.** A badge is drawn only when the value is the exception, not the norm:
  - Certificate: `Signed` → `status_dot_label` with a `success` dot and `text_muted` label; `Unsigned` → amber badge; `Invalid` → danger badge; `Unchecked` → plain faint text.
  - Quiet: `Supported` → plain 11.5px `text_muted` `Quiet`; `Uncertain` → amber `Maybe` badge; `Unsupported` → neutral pill (`surface_subtle` + `border` + `text_muted` `Interactive`); `Unknown` → plain faint text.
  - Orphaned apps carry a compact 17px amber pill (`CornerRadius::same(4)`) inline after the truncated name; the old `[orphaned]` text suffix is gone.
- Queue, confidence, and cleanup statuses keep their existing tone mapping.
- Warnings use tone text plus a warning badge or notice; never a lone icon.

### Table

- `egui_extras::TableBuilder` virtualization stays mandatory. Only visible rows render; 1,000+ apps must scroll smoothly.
- The table is an elevated `surface` card: radius 8, 1px `border`, zero inner margin.
- Header band: `surface_subtle`, painted before the table content with `CornerRadius { nw: 7, ne: 7, sw: 0, se: 0 }` and an opaque 1px `border` bottom rule. It is inset inside the card stroke, so the rounded card corners stay intact.
- Header is 32px, rows are 34px, `item_spacing.y = 0` inside the table scope so there are no dead hover gaps between rows.
- Column 0 of the header holds a tri-state `fluent_checkbox`: select-all when nothing is selected, indeterminate when partially selected, and clicking a fully selected table clears the selection (`RowAction::SelectAllFiltered` / `ClearSelection`).
- No zebra striping. No vertical column grid. Rows are separated by an opaque 1px `divider` line painted per rendered row at `y = (row_rect.bottom() - 1).round()`, full table width, clipped to the body viewport.
- Hover: automatic `hover` fill. Selection: `selection` fill plus a 3px `accent_text` bar on the left edge, inset 1px from the card border so it never covers the rounded stroke. `accent` only reaches 2.31:1 on the dark selected fill; `accent_text` clears 3:1 in both themes. Selected row text stays neutral.
- Columns: checkbox 42 (16px box centered), icon 26, Name remainder (>= 160), Publisher, Version, Size, Install date, Source, Certificate, Quiet.
- Slack distribution once the layout exceeds 890px available width:
  - Publisher: `(104 + slack * 0.34).min(360)`, min 104
  - Version: `(104 + slack * 0.16).min(176)`, min 104
  - Size: initial 90, min 84 (right-aligned, 18px right gutter)
  - Install date: initial 88, min 84
  - Source: `(72 + slack * 0.04).min(92)`, min 72
  - Certificate: initial 86, min 82
  - Quiet: initial 76, min 70
- Columns drop in one fixed order as width shrinks: Publisher, Certificate, Source, Quiet, Install date, Version. Name and Size never drop. The visible set is strictly nested.
- Version and Install date have explicit visibility guards in the builder, header, and body; a hidden column is never constructed.
- Header text is 11px semibold `text_muted`; the active sort column uses `text` plus the painted 7x4 chevron shared with the Startup table, 4px from the label. No font glyph. The Size header paints its own 18px gutter rather than inheriting `item_spacing`, so its label sits on the same right edge as the numbers in the body.
- Row cells:
  - Name: 12.5px semibold `text`, truncated with a full tooltip; a 4px accent dot appears when a custom note exists.
  - Publisher/Source: 12px `text_muted`; Version/Install date: mono 11.5 muted; Size: mono 11.5 `text`, right-aligned. A version string wider than its column steps down to the 10.5px mono size before anything clips, because a version never truncates mid-number.
  - Empty Publisher/Version/Size/Install date cells render `—` in `text_faint`.
- Checkbox is a 16px painted `fluent_checkbox` with a 4px radius, 1.25px `control_border`, and a 1.6px white vector checkmark; centered in its 42px column so it never hugs the card border, and carrying the AccessKit label `Select application`.
- Rows are click targets, not text: `selectable_labels` is off for the table. Inspector fields, paths, and modal bodies stay selectable.
- Context menu: Show details, Open install location, Open in Regedit, Verify signature, Search web, `Copy ▸`, Edit custom note, Hide app, Uninstall. `Copy ▸` is a nested submenu with Name, Publisher, Version, Install location, Uninstall command, Uninstaller SHA-256, Registry key, App ID, a divider, then Copy summary. Empty values keep the entry visible but disabled; the two actions that need a file are disabled when no local uninstaller resolved.
- Right-clicking inside a multi-row selection makes the hide/unhide entry bulk-aware.
- Keyboard: `Up`/`Down` step the focused row across the visible order and set the Inspector target; `Space` toggles the focused row's checkbox; `Ctrl+A` selects every visible row; `Shift+Click` extends the selection from the previous anchor across the visible order; `Delete` opens the bulk uninstall wizard. A step scrolls the row into view with `TableBuilder::scroll_to_row(row, None)`, never a forced re-centering, and only keyboard steps scroll.
- Shortcuts are suppressed while a text field owns the keyboard, a popup or context menu is open, or any modal/wizard is open.

### Hidden apps

- `Hidden` is a management view, not a second Applications list. It reuses the table, command bar, and inspector, but never offers uninstall: the primary CTA stays disabled there, and deleting is only possible after an explicit unhide.
- A hidden app leaves the Applications table, the selection, the counts, and the Disk Footprint treemap in the same frame.
- Header row above the command bar: 13px semibold `Hidden apps`, an 11px faint count, then right-aligned `Unhide selected` (secondary, disabled at zero selection) and `Unhide all` (ghost). Both use the 28px/radius-6 button shape so the header matches the command bar.
- Empty state: `No hidden apps` with the body `Right-click any application or use the Inspector to hide it from the main list.` and a `Back to Applications` secondary action.
- Hiding persists in `hidden_app_ids`, so hidden apps survive restarts and elevation restarts.

### Inspector

- Docked right panel (300–420px, default 340) on `canvas` with 0/12/8/8 margins and no separator line. It contains one elevated `surface` card: radius 8, 1px `border`, 14px padding.
- The panel cap tightens on narrow windows so the table keeps 480px. Opens on row click; Close restores table width.
- Header: 36px icon, name and publisher truncate in the remaining width; a compact 26x26 painter-drawn × ghost icon button is anchored right first so it never clips.
- Package rows are separated by 1px `divider` hairlines and pin their values right-aligned, truncating with a tooltip.
- Paths, commands, and registry keys use `well` mono blocks with a 1px `border`, radius 6, truncated with tooltip.
- Action buttons wrap with `horizontal_wrapped`; they never clip at minimum width. Because a `ui.scope` claims the rest of a wrapping row, the inspector applies `secondary_visuals`/`ghost_visuals` in place and adds `row_action_button`/`row_ghost_button` widgets, which report their true size and therefore wrap.
- Sections: Package (version, size, installed date, source, installer, architecture), Location, Uninstall (silent and interactive command, registry key), Note.
- Actions: Open folder, Regedit, Copy cmd, Verify signature, SHA-256, Search web — secondary buttons, disabled when their data is missing. `Copy cmd` carries the tooltip `Copy uninstall command`; the two file actions carry `No local uninstaller executable was found` while disabled. While a signature check runs, the buttons row is preceded by a spinner plus `Checking the uninstaller signature…`, the row's Certificate badge shows `Checking…` with an accent dot, and the status bar carries the transient message.
- A `Hide app` ghost toggle sits after the action buttons and reads `Unhide app` on the Hidden tab.
- The primary full-width `Uninstall` CTA is 30px tall and pinned below a 1px `divider`, outside the vertical `ScrollArea`, so it never scrolls away.

### Cards, notices, warnings

- Feature card: `surface` fill, opaque 1px `border`, radius 8, padding 12–14. Nested cards are not allowed.
- Recessed well: `well`/`surface_subtle` fill, opaque 1px `border`, radius 6. Used inside cards only.
- Notice: tone-soft fill, no stroke, radius 6, padding 10 x 7, 12px text.
- Warning: warning-soft card with a collapsed summary; expanded body stays 12px.
- Destructive notices use danger-soft and danger text, never accent.

### Wizard

- Steps: Review, Options, Progress, Leftovers. Done is a result state, not a fifth step.
- Stepper: 20px numbered circles. Complete = accent-soft fill with accent text; current = accent fill with white text; upcoming = surface fill with a hairline. Connector is a 1px divider. Labels are 12px.
- Content max width 980.
- One card per group. Footers align right: primary far right, secondary next, ghost last.
- Review: selected rows with name, metadata, warnings, and a Remove ghost action. Footer: Next primary disabled when empty, Cancel ghost.
- Options: two cards — Uninstall behavior (quiet mode, kill locking processes) and Safety (restore point, registry backup). Each row is a checkbox with an 11px muted explanation. Footer: Start uninstall primary, Back secondary, Cancel ghost.
- Progress: fraction label, progress bar, Abort danger, Skip current secondary, sunken mono log card, results grid with status badges.
- Leftovers: confidence groups, Select safe secondary, Clear ghost, size right-aligned, manual-review warning badge, registry accent badge, Clean primary. Empty state is a success notice plus Close.
- Done: 18px statistic values and 11px labels; success/danger tones; registry backup path; result badges; Close primary.
- Consent modal: process list, explicit destructive actions. Esc and backdrop do not dismiss.

### Modals

- `egui::Modal` with a black scrim alpha 120–140.
- Surface frame, 1px border, radius 8, padding 16, max width 420–460.
- Title 16 semibold; body 12–13; field labels 12.
- Note editor autofocuses, Ctrl+Enter saves, Esc cancels, six-row multiline.
- Delete confirmation: Cancel ghost, Delete danger.
- Confirmation and result dialogs (dead registry, notes) use the same frame: 16 semibold title, body 12–13, modal bodies in a `well` (radius 6, opaque 1px `border`) when they hold a list, and a pinned footer above an opaque `tokens.divider` hairline. The scrim is `from_black_alpha(128)`; `ui.separator()` is never used for structural lines because its stroke is translucent.
- Update modal: 500 wide, release notes in a sunken scroll card, detected mode as an Accent badge. Footer is `Download & Install`/`Download & Restart` primary, `Open on GitHub` secondary, `Later` ghost; while downloading it becomes `Cancel` ghost plus the manual link, and `Applying` is not dismissible by Esc or the backdrop. A release with no notes still renders the `Release notes` label with `No release notes were provided for this version.` instead of dropping the section.
- Uninstall History modal (`Tools ▾ → Uninstall history…`): 680 wide capped to the viewport (96px side margin), `surface` frame radius 10, 16 padding, title 16 semibold, `from_black_alpha(128)` scrim. A `well` summary strip (1px `border`, radius 6) reports the recorded removal count and the total estimated space reclaimed. A shared filter field narrows the rows live. The table is an elevated `surface` card (radius 8, zero inner margin) with a 32px `surface_subtle` header band, a 10px leading inset on the first column so it never starts on the card stroke, flush 34px rows, and opaque `divider` hairlines. Columns: Date (UTC, mono), Application (truncating), Source, Reclaimed (mono, right-aligned with the shared 18px gutter), Outcome. Only exceptions earn a badge — `Partial cleanup` (warning) and `Failed` (danger); `Uninstalled` and `Dead entry` stay quiet text. Zero rows render an empty state instead of the table. The pinned footer sits above an opaque `divider` hairline: `Clear history` (danger ghost) on the left arms an inline `Confirm clear` / `Keep` pair before deleting anything, and `Close` (primary) is right. Esc and the backdrop close it.
- Uninstall history persists in `uninstall-history.json` beside `gui-state.json`: newest first, capped at the latest 500 entries, written through a same-directory temporary file so a crash cannot truncate the log. A missing or malformed file starts an empty log with a warning instead of failing.
- Program Files cleanup dialog (`Tools ▾ → Clean up "Program Files" folders…`): footer is `Delete selected (N)` danger, `Rescan` secondary, `Close` ghost. Deleting folders is irreversible and has no modal of its own, so the first activation arms an inline `Confirm delete (N)` / `Keep` pair — the same two-step friction `Clear history` uses — and any change to the selection disarms it.
- Tools ▾ closes with a Settings group: an 11px `text_faint` `Settings` label over four persistent rows — `Quiet mode`, `Automatically end locking processes`, `Create restore point`, and `Back up registry leftovers before cleanup`, in the wizard's order — each the shared 16px `fluent_checkbox` (so it keeps the 1.5px focus ring) plus a 12.5px `text` label, with one 11px `text_muted` `Remembered for future uninstall runs` note indented 22px under the group. The rows toggle `PersistedState::{quiet, kill_locking, create_restore_point, backup_registry}`, which seed the wizard's Uninstall behavior and Safety cards for every new run; flipping one keeps the menu open (`CloseOnClickOutside`) while the action rows still `ui.close()` explicitly. Changing a row while a wizard is open also updates that run's matching checkbox so the two surfaces never disagree. Remembering `backup_registry` off never weakens the safety engine: registry leftovers are still kept instead of being deleted without a `.reg` backup.
- Global shortcuts are suppressed while any modal is open.

### Startup Manager

- Header: 16 semibold title, live counts (`44 enabled` success pill, faint `·`, `6 disabled` muted), ghost Refresh and spinner on the right.
- Loading, warning, and empty states use the standard card/notice rules. A filter or search that matches nothing gets its own "No startup entries match" card with a `Clear search and filters` ghost action.
- Toolbar: the shared search field (300 wide, or 240 below 760px available) followed by quiet chips `Enabled`, `Disabled`, `User`, `Machine`, then `Clear filters (N)` when a chip is active and `Clear` when the query is non-empty. The row wraps at 960px; it never clips.
- Table: the same elevated `surface` card as the Applications table — radius 8, 1px `border`, zero inner margin, 32px `surface_subtle` header with rounded top corners, flush 34px rows (`item_spacing.y = 0`), opaque `divider` per-row hairlines. Like the app table, cells are not text-selectable.
- Columns: Enabled 70, Name 130 min (grows), Command 220 min (remainder, truncating), Source 76 min, Scope 82 min, Delete 80. The set needs 698px, so it fits the 936px central panel at the 960px minimum window.
- Every data column header is a sortable button, built on `egui::Button`: 11 semibold `text_muted`, `text` when active, an `overlay_hover`/`overlay_pressed` fill on the label, and a `Sort by <column>` tooltip. The active column paints an 8x14 vector chevron (a 7x4 triangle) in `text`.
- Sorting is deterministic: `Enabled` puts enabled entries first while ascending, the other columns are case-insensitive alphabetical over the displayed label, and the case-insensitive `Name` then stable id always break ties. The filter/sort result is memoized per (listing revision, query, chips, sort).
- The Enabled cell uses `fluent_checkbox` (16px, radius 4, 1.25px `control_border`, white check) inset 10px from the card edge, carrying the AccessKit label `Enable startup entry`; it is disabled while an entry operation is pending.
- Name: 20px tinted initial tile from the icon fallback palette, the standard 8px item gap, then 12.5 semibold. Disabled rows replace the tile with a `sunken`/`text_muted` neutral tile and drop the name to regular weight in `text_muted`.
- Command: mono 11.5 `text_muted`, explicit single-line truncation, full command on hover.
- Source and Scope are 11px pills at radius 9, using `PillTone`: `Quiet` (`sunken` fill, `text_muted`) and `Accent` (`accent_soft` fill, `accent_text`). `Run`/`RunOnce` and `User` are Quiet; `Folder`/`Task` and `Machine` are Accent. These are category tones, never success/warning/danger.
- Delete is a danger ghost action, right-aligned to the table edge, opening the shared delete confirmation modal. It is disabled with an explanatory tooltip for `Machine` entries while RBU runs unelevated.
- Row context menu: Enable/Disable, `Copy ▸` (Name, Command, Location / Key), Open file location, Reload list, then `Delete entry…`.
- Keyboard: `Up`/`Down` move a focused row across the visible order with the same `selection` fill the app table uses, scrolling it into view on the keyboard step only. Enable/disable and delete stay click-only so a stray keypress never changes what starts with Windows.
- No zebra striping and no vertical grid, same as the app table.

### Disk Footprint strip

- Bottom panel above the status bar, Applications tab only, on `canvas` with 12/12/0/8 margins and no separator line. The panel contains one elevated `surface` card (radius 8, 1px `border`, 12 x 8 padding).
- Collapsible header: 12.5 semibold title plus 11 muted summary. Hidden when no visible app reports a size or while the uninstall wizard is open.
- Header controls: `segmented_toggle` with `Linear | Balanced` (sunken track, 1px `border`, 22px segments, active segment `raised` + 1px `border`) and a `neutral_toggle_chip` for `Hide games`.
- Strip: 64px tall, one painter pass, nested inside a `well` frame (radius 6, 1px `border`, 2px margin). Up to 24 tiles; tiles whose projected area is under 480px or projected width under 8px fold into `Other`.
- Each tile is a `TreemapTint` fill inset 1.5px, radius 4, with a 1px inside stroke in `tint.border`. No tile ever touches the well edge.
- Linear area is proportional to bytes; Balanced applies a 0.4 power curve for readability while labels, totals, and percentages stay linear. Games are amber (source `Steam` or launcher command/install-path match) even when reported under Registry.
- Ring only for state: hover 1px `control_border_hover`, selected 1.5px `accent_text`, focused 2px `focus`. Hover lifts the fill 8% toward white in dark, 6% toward black in light. `border_strong` is a 1.31–1.51 hairline on the tint and never reads as a state cue.
- Labels: 2 lines (name 12 semibold, size 10.5 mono) when 76x34 or larger; a single elided line at 54x20; none below that.
- Header right hint `Click to inspect · Ctrl+Click selects` only at a 1180px window or wider; the threshold is measured on the window, never on the already-inset card.
- Click focuses and scrolls the table row; Ctrl+Click toggles the uninstall checkbox. Tooltip is instant and constrained inside the window.

### Status bar

- `sunken` fill, 26px high, 11px text, with an opaque 1px `border` top hairline painted at `top + 0.5` instead of a frame stroke.
- Left: tab-aware summary. Applications shows shown/total, selected count and size; Startup shows `X enabled · Y startup items`, switching to `N shown / Y startup items · X enabled` while a filter is active; Hidden shows `X hidden · Y shown`. Scanning shows a spinner and accent text here only.
- Right: `F5 rescan · Ctrl+F search` in `text_faint`, then the transient status with an 8px tone dot.
- Long status truncates with a tooltip. Success/danger status decays after 10 seconds.

## Truncation

- Single-line truncation with full-value tooltip: table Name/Publisher/Source, inspector paths/commands/registry keys, startup Name/Command, leftover display names.
- Fixed columns never truncate mid-number.
- Modal body and warnings wrap. Logs scroll. Empty values use an em dash in `text_faint`.

## Accessibility

- Shortcuts: Ctrl+F focuses search (every tab, including Hidden without leaving it), F5 rescans, Ctrl+A selects every visible row on Applications and Hidden, Delete opens the uninstall wizard for the selection on Applications only, Up/Down step the table focus and Space toggles it on Applications and Hidden, and Shift+Click extends the checkbox selection across the visible order. Shortcuts are suppressed while any widget holds keyboard focus (`egui_wants_keyboard_input`), so a focused control — not a stray keypress — is what gates Delete.
- The Uninstall History modal owns the keyboard while open: Esc and the backdrop close it, and `Clear history` needs a second activation (`Confirm clear`) before the log is deleted.
- Focus ring: 1.5px `focus`, painted outside the widget by `ui::focus_ring`, visible in both themes. `egui` paints none of its own for buttons, chips, segments, or headers, so every focusable painted control calls the helper; Space and Enter activate any `Sense::click` widget through `Response::clicked()`.
- Every checkbox has an AccessKit label. Decorative icons are unlabeled.
- Text contrast at least 4.5:1; control outlines and focus at least 3:1 (`control_border` is measured on both surface and canvas). Both themes tested independently.
- Status is always text plus tone; never color alone.
- Control hit heights are 26–28; table rows are 34.
- Empty, loading, warning, and error states are explicit.
- Disabled primary actions are blocked at the widget level, not only visually.

## egui 0.35 mapping

- Fonts: `FontDefinitions` + `FontData::from_owned`, custom `FontFamily::Name("semibold")`, `Context::set_fonts`.
- Colors: `Visuals`, `WidgetVisuals`, `Selection`, `Stroke`, `CornerRadius`, `Shadow`.
- Surfaces: `Frame::new().fill().stroke().corner_radius().inner_margin()`.
- Panel hairlines: `Frame::new()` with no stroke, then `ui.painter().hline(x_range, y, Stroke::new(1.0, tokens.border))` at the panel edge.
- Stateful buttons: response helpers that open `ui.scope`, set `visuals.widgets.inactive/hovered/active` fills and strokes, add the `Button`, and return the `Response`. A row that must wrap uses `secondary_visuals`/`ghost_visuals` in place plus `row_action_button`/`row_ghost_button`, because a `scope` claims the remaining row width and prevents wrapping.
- Title bar alignment: `ui.allocate_ui_with_layout(vec2(available, BAR_HEIGHT), Layout::left_to_right(Align::Center), ...)` around the whole row.
- Theme menu: a custom ghost trigger plus `egui::Popup::menu(&response).show(|ui| ...)`; no `ComboBox`.
- Chips and checkboxes: custom painted widgets (`allocate_exact_size` + `Sense::click`, painter strokes/fills), with `WidgetInfo::selected(...)` for AccessKit and a `Key::Space` activation check on the focused checkbox.
- Segmented toggle: `Frame` sunken track + scoped `Button`s with `raised` fill and 1px border on the active segment.
- Badges: opaque `tone_soft` fill + 1px `tone_border` + `Label` + `on_hover_text`; neutral renders plain text.
- Table: elevated card `Frame`, `TableBuilder`, 32px header, 34px rows, `item_spacing.y = 0`, painted header band before the body, per-row clipped dividers, `fluent_checkbox` in the selection column.
- Inspector: `Panel::right` on canvas, inner `Frame` card, `ScrollArea` plus a pinned footer outside it.
- Modals: `egui::Modal::new(Id).frame(...).backdrop_color(...).show(ctx, ...)`.
- Notices: `notice(ui, Tone, text)` helper in `ui/mod.rs`.

## Do not

- No CSS, HTML, Tauri, browser tooling, or web fonts.
- No pure black or pure white surfaces in dark mode.
- No emoji as structural icons.
- No translucent stroke on a panel or card edge; structural hairlines are opaque tokens.
- No accent on non-interactive decoration. One documented exception remains: the `Accent` `PillTone` on startup Source/Scope.
- No vertical grid lines in the app table. Dividers, hover, and selection carry rows.
- No zebra striping in the app or startup tables.
- No static outlines on ghost buttons, nav tabs, inactive chips, or badges.
- No dot-only status. Neutral values are text, not diamonds.
- No color-only status; no unlabeled checkbox.
- No badge for the default value (Signed, Quiet, Unchecked); badges mark exceptions only.
- No blocking registry, filesystem, signature, or process calls in `App::ui`.
- No extra dependencies for icons, fonts, or layout.
