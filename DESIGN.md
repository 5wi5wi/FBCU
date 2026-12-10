# Rust Bulk Uninstaller — Design System

Native Windows utility for bulk software removal. The interface is dense, calm, and keyboard-first: a working tool, not a showcase. Win11 Fluent restraint sets the tone — quiet surfaces, hairline separations, and color reserved for state.

`crates/rbu-gui/src/theme.rs` is the implementation source of truth for tokens. This document is the contract: components follow these rules unless a deliberate, documented exception is added here.

## Principles

1. **Native first.** Segoe UI, 30px table rows, hairline borders, compact controls, standard Windows keyboard behavior. No web styling, web fonts, or browser tooling.
2. **Density with air.** Rows stay tight, but every section gets a clear 8/12/16 gap. Borders separate; whitespace groups.
3. **Color is state.** Accent marks primary action, focus, selection, and the current wizard step. Success, warning, and danger appear only on status. Neutral values stay neutral.
4. **No decoration without information.** No gradients in UI chrome, no emoji icons, no color-only meaning. Dividers, icons, and badges must earn their pixels.
5. **Truncate variable text, never numbers.** Names, paths, commands, and messages truncate with a full-value tooltip. Version, size, and date strings never truncate mid-value.

## App icon

- Master art: `assets/rbu-icon.svg` (transparent outside the octagon).
- Generator: `assets/make-icon.ps1` produces `assets/rbu-512.png`, `assets/rbu-256.png`, `assets/rbu-64.png`, and `assets/rbu.ico` (16–256px multi-resolution).
- The top bar renders the 22px PNG. The executable icon comes from the ICO.

## Color tokens

All values are defined in `theme.rs`. Hairlines are intentionally low contrast and never carry state alone.

| Token | Light | Dark | Use |
|---|---|---|---|
| `canvas` | `#F3F5F8` | `#12161C` | app background, table background |
| `surface` | `#FFFFFF` | `#1A2029` | cards, panels, top bar, menus |
| `raised` | `#FFFFFF` | `#222A35` | popups, open controls |
| `sunken` | `#E8EDF3` | `#0D1117` | search field, logs, chips, status bar |
| `hover` | `#E8EEF6` | `#232C38` | opaque hover fallback for rows/controls |
| `pressed` | `#DDE7F3` | `#2B3543` | opaque pressed fallback |
| `border` | `#DCE2E9` | `#2C3542` | card/input hairline base |
| `border_strong` | `#C6D0DB` | `#3B4757` | hovered control border, active stroke |
| `divider` | `rgba(26,36,48,30)` | `rgba(230,234,240,14)` | table row/header lines, bar separators |
| `overlay_hover` | `rgba(26,36,48,16)` | `rgba(255,255,255,16)` | ghost control hover |
| `overlay_pressed` | `rgba(26,36,48,30)` | `rgba(255,255,255,28)` | ghost control pressed |
| `text` | `#1A2430` | `#E6EAF0` | primary text |
| `text_muted` | `#4A5563` | `#A8B2C0` | secondary text, inactive chips |
| `text_faint` | `#626E7C` | `#8A95A4` | hints, neutral status, keycaps |
| `accent` | `#0F6CBD` | `#2D6CB5` | primary fill, current step, selection bar |
| `accent_hover` | `#0C5AA0` | `#3A7FD0` | primary hover |
| `accent_pressed` | `#0A4F8C` | `#235C9E` | primary pressed |
| `accent_text` | `#0B5CAB` | `#8CB8EE` | accent text on light surfaces |
| `accent_soft` | `#E5F0FB` | `#1B2C42` | accent wash where an opaque tint is needed |
| `accent_tint` | `rgba(15,108,189,30)` | `rgba(45,108,181,60)` | active filter chips |
| `selection` | `#D8E7F8` | `#24405F` | selected table rows |
| `focus` | `#0F6CBD` | `#6CB0FF` | keyboard focus stroke |
| `success` / `success_soft` | `#1E7A3C` / `#E6F4EA` | `#7CC495` / `#163023` | signed, quiet, complete |
| `warning` / `warning_soft` | `#8A5A00` / `#FFF4D6` | `#E2B45E` / `#33280F` | unsigned, maybe quiet, caution |
| `danger` / `danger_soft` | `#B42318` / `#FDE7E5` | `#EF9A9A` / `#3A1D1D` | invalid, failed, destructive |
| `stripe` | `#F7F9FB` | `#1E252F` | legacy. The app table no longer uses zebra striping. |

### Measured contrast

Text on surfaces, both themes:

| Pair | Light | Dark |
|---|---|---|
| `text` on surface / canvas | 15.68 / 14.36 | 13.56 / 15.03 |
| `text_muted` on surface / canvas | 7.58 / 6.94 | 7.64 / 8.46 |
| `text_faint` on surface / canvas | 5.20 / 4.76 | 5.39 / 5.98 |
| `accent_text` on surface | 6.70 | 7.96 |
| white on `accent` | 5.38 | 5.35 |
| `focus` on canvas | 4.93 | 8.03 |

Status text on translucent badge fills (badge alpha 16 light / 44 dark):

| Tone | Light canvas / surface | Dark canvas / surface |
|---|---|---|
| success | 4.53 / 4.95 | 6.33 / 5.61 |
| warning | 4.97 / 5.45 | 6.72 / 5.91 |
| danger | 5.45 / 5.92 | 6.14 / 5.46 |

Accent text on active chip tint: light 5.23 canvas / 5.69 surface; dark 7.07 canvas / 6.34 surface.

Startup category pills (`PillTone`), text on its own fill: Quiet 6.44 light / 8.83 dark; Accent 5.81 light / 6.87 dark. Disabled startup rows keep `text_muted` on `canvas`, `surface`, `hover` and `pressed` (worst case 6.06 light / 5.79 dark) and use `text_muted` on `sunken` for the neutral tile.

Icon fallback pairs are all at least 6.92:1. Hairlines are intentionally about 1.3:1 and are never the only signal.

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

## Typography

- Families: Segoe UI, Segoe UI Semibold, Cascadia Mono with Consolas fallback. Bundled egui fonts tail every family for non-Latin coverage.
- Sizes:
  - brand: 14 semibold
  - page/modal title: 16 semibold
  - section title: 13 semibold
  - body: 13
  - secondary: 12
  - caption/status/table header: 11
  - table header: 11 semibold
  - mono (paths, versions, dates, sizes, logs, commands): 11.5
  - done statistic: 18 semibold
  - search keycap hint: 10 faint
- Headers never wrap. Version, install date, size, and startup command use the mono face.
- Size is right-aligned. Dates and versions are left-aligned. Numeric strings never truncate mid-string.
- Truncated variable text always exposes the full value in a tooltip.

## Spacing and shape

- Rhythm: 2, 4, 6, 8, 10, 12, 16, 24.
- Panel padding: 12 x 8. Card padding: 12. Modal padding: 16.
- Section gap: 8. Group gap: 12. Page gap: 16.
- Corner radii:
  - 6: fallback app icon
  - 4: buttons, inputs, mono blocks, small notices
  - 6: cards, notices, progress log, stat blocks
  - 8: modals
  - 9+: pill badges and chips
- Heights:
  - top bar: 40
  - search/filter toolbar: 30 natural height, single row that wraps
  - buttons: 26
  - nav tabs: 28
  - chips: 24
  - badges: 18
  - table header/rows: 30
  - status bar: 26
- The toolbar must wrap at 960 x 600 and at 150% DPI without clipping. The table hides secondary columns below 900px available width.

## Components

### Buttons

All buttons are 26px high, radius 4, horizontal padding 10 x 4. Hover and pressed states are state-driven; no static fill or outline should freeze them.

- **Primary.** Accent fill, white 13px text. Hover `accent_hover`; pressed `accent_pressed`. One per view region (Uninstall, Start, Clean, Save, Close).
- **Primary disabled.** Sunken fill, faint text, no border, no hover, pointer input blocked. Use `ui.add_enabled_ui(enabled, ...)` so AccessKit reports disabled. At zero selection the top-bar CTA drops the count and stays understated.
- **Secondary.** Surface fill with a translucent hairline (`border` at 67%). Hover `hover` fill and `border_strong` at 82%; pressed `pressed`. Used for Back, Skip, Select safe, Open folder, Regedit, Copy cmd.
- **Ghost.** Transparent, no stroke, muted 13px text. Hover `overlay_hover`; pressed `overlay_pressed`. Used for Cancel, Clear, Close, top-bar admin/theme/Rescan controls, and low-emphasis actions.
- **Danger.** Translucent danger tint (alpha 30 idle, 48 hover, 64 pressed), danger text, no heavy border. Used for Abort, End processes, Delete confirmation, Cleanup confirmation.
- **Danger ghost.** Transparent row action with muted text at rest. Hover and press switch the text to danger and add a danger tint (alpha 28 hover, 44 pressed). Used for startup row Delete.
- Disabled secondary/ghost buttons use sunken or transparent fill, faint text, and never accent fill.
- Shortcut hints live in tooltips, not in button labels.

### Title bar

- The in-app top bar is the window title bar. Native decorations are off.
- 40px high, `surface` fill, `divider` bottom line.
- Left group: 22px app icon, 8px gap, 14px semibold product name, 10px gap, a 1 x 16px divider, 10px gap, then navigation.
- Right group, left to right: admin state, theme selector, Rescan, primary CTA, window controls. 8px between controls. Rescan is disabled and reads `Scanning…` while a scan is running.
- `Restart as admin` is a ghost button. When elevated, it becomes a 22px success pill: `success_soft` fill, 1px `success` border, 11.5px semibold `success` text, 6px dot, 9px horizontal padding, radius 11. It is vertically centered with the other right-group controls and never stretches to the bar height.
- Theme selector is a ghost-styled combo: transparent idle fill, no border, `overlay_hover`/`overlay_pressed` fills, 12px muted label. It never reads as a boxed field.
- `Uninstall selected (N)` is the only accent-filled control. It is primary only when N > 0; at zero it is a disabled sunken button with no count.
- Window controls stay flush right at 46 x 40 with 1px glyphs. Hover uses `hover`; pressed uses `pressed`; Close hover is `#C42B1C` with a white glyph. That red is the only hardcoded chrome color.
- Drag anywhere outside the controls; double-click maximizes. Resize zones are 5px on left, right, and bottom, plus bottom corners. The top edge is reserved for dragging.
- Undecorated windows lose native Snap Layouts hover; this is accepted.

### Window state

- Placement (`x`, `y`, inner `width`/`height`, `maximized`) persists in `gui-state.json` and is applied before the window exists, so RBU reopens exactly where it was left.
- Minimum size is 960 x 600. Smaller or oversized saved sizes are rejected and the default 1280 x 800 window opens instead.
- Coordinates are never captured while the window is minimized (Windows reports roughly -32000), and saved rects are rejected on NaN, infinite values, the minimized sentinel, and positions that leave nothing inside the virtual desktop, so a disconnected monitor cannot restore an off-screen window.
- Geometry is debounced while the window is dragged or resized and written synchronously when it closes or restarts elevated.

### Navigation

- Applications | Startup | Hidden is a flat underline tab triple, 28px high, radius 4 on the hover fill.
- Idle: transparent, `text_muted` 12.5px. Hover: `overlay_hover` fill.
- Selected: transparent fill, `text` 12.5px semibold, 2px `accent` underline inset 8px from each side, painted at the bottom of the tab.
- No capsule, no static outline, no accent-soft block.
- Counts live in the status bar, not in the tab labels. One documented exception: the Hidden tab appends ` · N` in the same 12.5px weight when at least one app is hidden, because a management view that is easy to forget must stay discoverable. It is never a pill and never carries a tone.
- The tab row reflows in three densities so it never clips at the 960px minimum window width:
  - full (1180px and wider): product name, version label, all three tabs
  - compact (1080-1180px): product name, no version label
  - tight (below 1080px): `RBU` monogram with the full name in its tooltip

### Search and filter toolbar

- One `horizontal_wrapped` row directly on the canvas. No outer card, no separate search strip.
- Search field:
  - Width 300 when at least 760px is available, otherwise 240.
  - `sunken` background, no idle/hover border, radius 6, left inset 26, right inset 10, vertical inset 4.
  - Painted 1.4px magnifier circle and handle at the left. Faint when idle, accent when focused.
  - When empty and unfocused, paint a `Ctrl+F` keycap hint at the right: 10px faint text, 16px high, 10px horizontal padding, `surface` fill, 1px hairline, radius 3.
  - Focus uses the standard 1px `focus` ring. Ctrl+F focuses the field.
- Filter chips follow the field in the same wrapped row:
  - Hide system, Store apps, Orphaned, Invalid uninstallers, Unsigned.
  - Every chip has a tooltip. No icon-only chips.
- `Clear filters (N)` is a ghost button and appears only when toggles differ from defaults.
- `Clear` is a ghost button and appears only when the search query is non-empty.
- At narrow widths the chips wrap below the field; the toolbar grows naturally and never clips.

### Chips

- Capsule: 24px high, 12px text, 8 x 3 padding, radius 12.
- Inactive: `sunken` recessed fill, no border, `text_muted` text. Hover `overlay_hover`; pressed `overlay_pressed`.
- Active: `accent_tint` fill, no border, `accent_text` 12px semibold text.
- Selected state is exposed to AccessKit.
- Chips filter only. They never carry navigation or destructive actions.

### Badges and status cells

- Pill: 18px high, 11px text, 6 x 2 padding, radius 9.
- Toned badge: translucent tone fill (alpha 16 light / 44 dark), no stroke, tone-colored text. Always names the state. Tooltip carries the detail.
- Neutral badge becomes plain 11px `text_faint` text — no pill, no dot.
- Color is never the only signal. Every badge or status cell keeps its text label.
- Certificate: `Signed` success, `Unsigned` warning, `Invalid` danger, `Unchecked` plain faint.
- Quiet: `Quiet` success pill, `Maybe` warning pill, `Interactive` plain muted text, `Unknown` plain faint text. No dot markers.
- Queue: Succeeded, Running, Failed, Timed out, Skipped, Cancelled, Reboot required, Dry run.
- Confidence: Very good, Good, Questionable, Bad.
- Warnings use tone text plus a warning badge or notice; never a lone icon.

### Table

- `egui_extras::TableBuilder` virtualization stays mandatory. Only visible rows render; 1,000+ apps must scroll smoothly.
- Header and rows are 30px. Icon size is 20px. Checkbox column is 26px wide.
- No zebra striping. No vertical column grid. Rows are separated by a 1px `divider` line.
- Row dividers are painted per rendered row at `y = (row_rect.bottom() - 1).round()`, full table width, clipped to the table body viewport. They must stay aligned while scrolling and must not paint over the header or status bar.
- Header bottom gets the same 1px divider, painted after the table body from the captured header rect.
- Hover: automatic `hover` fill. Selection: `selection` fill plus a 2px accent bar on the left edge. Selected row text stays neutral; the table scopes `selection.stroke` to the text token so selection does not recolor every label.
- Columns: checkbox, icon, Name, Publisher, Version, Size, Install date, Source, Certificate, Quiet.
- Minimum column widths (add 8px item spacing between adjacent columns):
  - checkbox 26
  - icon 30
  - Name 150
  - Publisher 90
  - Version 96
  - Size 68
  - Install date 80
  - Source 62
  - Certificate 84
  - Quiet 64
- Publisher starts at 90 and grows toward 120 only after the visible set fits at its minima; Name is the remainder and absorbs all other slack.
- Columns drop in one fixed order as width shrinks: Publisher, Certificate, Source, Quiet, Install date, Version. Name and Size never drop. The visible set is strictly nested, so narrowing can never re-enable one column while hiding another.
- Version, Size, and Install date stay visible at 800-950px table width; the compact below-900 mode is gone.
- Size is right-aligned. The Size cell and Size header reserve 8px on the right in addition to the 8px column gap, giving a 16px gutter before Install date.
- Header text is 11px semibold `text_muted`; the active sort column uses `text` plus the painted 7x4 chevron shared with the Startup table, never a font glyph. Other headers stay quiet.
- Row text: Name 13, Publisher/Source 12 muted, Version/Install date/Size mono 11.5. Size is right-aligned.
- Name cell may show a 4px accent dot when a custom note exists. The note itself lives in the inspector and a rich tooltip.
- Warnings and notes belong in tooltips, not extra rows.
- There is no custom-note column.
- Columns are resizable. Reset column widths when the available table width changes.
- Fallback icon: deterministic tinted 6px rounded square from the palette above, centered semibold letter, no outline. Real icons keep their native colors.
- Checkbox has an AccessKit label (`Select application`). The icon is decorative.
- Rows are click targets, not text: `selectable_labels` is off for the table, so dragging a row never highlights cell text or starts a copy selection. Inspector fields, paths, and modal bodies stay selectable.
- Context menu: Show details, Open install location, Open in Regedit, `Copy ▸`, Edit custom note, Hide app, Uninstall. `Copy ▸` is a nested submenu with Name, Publisher, Version, Install location, Uninstall command, Registry key, App ID, a divider, then Copy summary. Empty values keep the entry visible but disabled; every copy shows `Copied <label> to clipboard` in the status bar. The summary copies a six-line `Name`/`Publisher`/`Version`/`Source`/`Location`/`Uninstall` block.
- Right-clicking inside a multi-row selection makes the hide/unhide entry bulk-aware (`Hide 3 selected apps`).

### Hidden apps

- `Hidden` is a management view, not a second Applications list. It reuses the table, search bar, chips, and inspector, but never offers uninstall: the primary CTA stays disabled there, and deleting is only possible after an explicit unhide.
- A hidden app leaves the Applications table, the selection, the counts, and the Disk Footprint treemap in the same frame. Hiding clears the row from the selection so a bulk uninstall cannot reach it.
- Header row above the toolbar: 13px semibold `Hidden apps`, an 11px faint count, then right-aligned `Unhide selected` (secondary, disabled at zero selection) and `Unhide all` (ghost).
- Empty state: `No hidden apps` with the body `Right-click any application or use the Inspector to hide it from the main list.` and a `Back to Applications` secondary action.
- Hiding persists in `hidden_app_ids`, so hidden apps survive restarts and elevation restarts.

### Inspector

- Docked right panel (300–420px, default 320) with a `surface` fill and resize handle; the cap tightens on narrow windows so the table keeps 480px. Opens on row click; Close restores table width.
- Header: 32px icon, name and publisher truncate in the remaining width; ghost Close is anchored right first so it never clips.
- Package rows pin the value cell to `available_width` and truncate with a tooltip.
- Paths, commands, and registry keys use sunken mono blocks sized to the panel width, 1px 60% border, radius 4, truncated with tooltip.
- Action buttons wrap with `horizontal_wrapped`; they never clip at minimum width.
- Status uses the same badge rules as the table; neutral states are plain text.
- Sections: Package (version, size, installed date, source, installer, architecture), Location, Uninstall (silent and interactive command, registry key), Note.
- Actions: Open folder, Regedit, Copy cmd — secondary buttons, disabled when data is missing. `Copy cmd` carries the tooltip `Copy uninstall command`.
- A `Hide app` ghost toggle sits after the action buttons and reads `Unhide app` on the Hidden tab. Its label pins `TextWrapMode::Extend`, so it wraps to the next line instead of breaking mid-word at the 300px minimum width.
- Note section shows the text or a faint `No note`; Edit/Add note is ghost.
- Full-width primary Uninstall at the bottom. The panel scrolls independently.

### Cards, notices, warnings

- Card: `surface` fill, 1px border at 67% alpha, radius 6, padding 12.
- Notice: tone-soft fill, no stroke, radius 6, padding 10 x 7, 12px text. No nested cards beyond one level.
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
- Surface frame, 1px border at 65% alpha, radius 8, padding 16, max width 420–460.
- Title 16 semibold; body 12–13; field labels 12.
- Note editor autofocuses, Ctrl+Enter saves, Esc cancels, six-row multiline.
- Delete confirmation: Cancel ghost, Delete danger.
- Update modal: 500 wide, release notes in a sunken scroll card, detected mode as an Accent badge. Footer is `Download & Install`/`Download & Restart` primary, `Open on GitHub` secondary, `Later` ghost; while downloading it becomes `Cancel` ghost plus the manual link, and `Applying` is not dismissible by Esc or the backdrop.
- Global shortcuts are suppressed while any modal is open.

### Startup Manager

- Header: 16 semibold title, live counts (`44 enabled` success pill, faint `·`, `6 disabled` muted), ghost Refresh and spinner on the right.
- Loading, warning, and empty states use the standard card/notice rules. A filter or search that matches nothing gets its own "No startup entries match" card with a `Clear search and filters` ghost action, never the empty-list copy.
- Toolbar: the shared search field (300 wide, or 240 below 760px available) followed by quiet chips `Enabled`, `Disabled`, `User`, `Machine`, then `Clear filters (N)` when a chip is active and `Clear` when the query is non-empty. The row wraps at 960px; it never clips.
- Table: header 30 and 30px row cells on a 36px pitch (the 6px item spacing), exactly the Applications rhythm, so the two tables scroll alike. No stripes; per-row clipped dividers with the same logic as the app table. Like the app table, cells are not text-selectable.
- Columns: Enabled 70, Name 130 min (grows), Command 220 min (remainder, truncating), Source 76 min, Scope 82 min, Delete 80. The set needs 698px, so it fits the 936px central panel at the 960px minimum window.
- Every data column header is a sortable button, built on `egui::Button` so keyboard focus, Space/Enter activation and the AccessKit role come from the platform: 11 semibold `text_muted`, `text` when active, an `overlay_hover`/`overlay_pressed` fill on the label, and a `Sort by <column>` tooltip. Header text starts at the cell edge so it lines up with the row content below. The active column paints an 8x14 vector chevron (a 7x4 triangle) in `text`; no font glyph is used, so the arrow cannot go missing.
- Sorting is deterministic: `Enabled` puts enabled entries first while ascending, the other columns are case-insensitive alphabetical over the displayed label, and the case-insensitive `Name` then the stable id always break ties, so equal rows never swap between frames. The filter/sort result is memoized per (listing revision, query, chips, sort) and is never recomputed for a repaint.
- Checkboxes carry AccessKit label `Enable startup entry`.
- Name: 20px tinted initial tile from the icon fallback palette, the standard 8px item gap, then 12.5 semibold. Disabled rows replace the tile with a `sunken`/`text_muted` neutral tile and drop the name to regular weight in `text_muted`, so enabled rows stay scannable without a contrast regression.
- Command: mono 11.5 `text_muted`, explicit single-line truncation (`TextWrapMode::Truncate`), full command on hover.
- Source and Scope are 11px pills at radius 9, using `PillTone`: `Quiet` (`sunken` fill, `text_muted`) and `Accent` (`accent_soft` fill, `accent_text`). `Run`/`RunOnce` and `User` are Quiet; `Folder`/`Task` and `Machine` are Accent. These are category tones, never success/warning/danger, and every pair measures at least 4.5:1 in both themes.
- Delete is a danger ghost action, right-aligned to the table edge, that opens the shared delete confirmation modal (which now names the entry). It is disabled with an explanatory tooltip for `Machine` entries while RBU runs unelevated.
- Row context menu: Enable/Disable, `Copy ▸` (Name, Command, Location / Key), Open file location, Reload list, then `Delete entry…`. Open file location resolves the executable through the same command tokenizer the runner uses and opens its folder; the file probing happens on the worker thread, never in `App::ui`.
- No zebra striping and no vertical grid, same as the app table.

### Disk Footprint strip

- Bottom panel above the status bar, Applications tab only. Collapsible header 12.5 semibold plus 11 muted summary; hidden when no visible app reports a size or while the uninstall wizard is open.
- Strip 56px, one painter pass, `TreemapTint` fills (see Color tokens). Tiles inset 1.25px with 3px corners so the surface reads as the gutter; no per-tile border.
- Chevron is a 18px painter triangle in `text_muted`, not a font glyph.
- Header controls: `Hide games` and `Linear | Balanced` chips on the right. Linear area is proportional to bytes; Balanced applies a 0.4 power curve for readability while labels, totals, and percentages stay linear. Games are amber (source `Steam` or launcher command/install-path match) even when reported under Registry.
- Ring only for state: hover 1 `border_strong`, selected 1.5 `accent`, focused 2 `focus`. Hover lifts the fill 8% toward white in dark, 6% toward black in light.
- Labels: 2 lines (name 12 semibold, size 10.5) when 76x34 or larger; a single elided line at 54x20; none below that.
- Header right hint `Reported sizes · Click to inspect · Ctrl+Click selects` only at 760px or wider.
- Click focuses and scrolls the table row; Ctrl+Click toggles the uninstall checkbox. Tooltip is instant and constrained inside the window.

### Status bar

- Sunken fill, top `divider`, 26px high, 11px text.
- Left: tab-aware summary. Applications shows shown/total, selected count and size; Startup shows `X enabled · Y startup items`, switching to `N shown / Y startup items · X enabled` while a search or chip filter is active; Hidden shows `X hidden · Y shown`. Scanning shows a spinner and accent text here only; no inline scan progress row pushes the table down.
- Right: `F5 rescan · Ctrl+F search` in `text_faint`, then the transient status with an 8px tone dot.
- Long status truncates with a tooltip. Success/danger status decays after 10 seconds.

## Truncation

- Single-line truncation with full-value tooltip: table Name/Publisher/Source, inspector paths/commands/registry keys, startup Name/Command, leftover display names.
- Fixed columns never truncate mid-number.
- Modal body and warnings wrap. Logs scroll. Empty values use an em dash in `text_faint`.

## Accessibility

- Shortcuts: Ctrl+F focuses search, F5 rescans, Ctrl+A selects all filtered, Delete opens the uninstall wizard for selection. Shortcuts are suppressed while a modal is open and Delete is guarded by table focus.
- Focus ring: 1px `focus`, visible in both themes.
- Every checkbox has an AccessKit label. Decorative icons are unlabeled.
- Text contrast at least 4.5:1; focus and non-text controls at least 3:1. Both themes tested independently.
- Status is always text plus tone; never color alone.
- Button and chip hit heights are 24–26. Table rows are 30.
- Empty, loading, warning, and error states are explicit.
- Disabled primary actions are blocked at the widget level, not only visually.

## egui 0.35 mapping

- Fonts: `FontDefinitions` + `FontData::from_owned`, custom `FontFamily::Name("semibold")`, `Context::set_fonts`.
- Colors: `Visuals`, `WidgetVisuals`, `Selection`, `Stroke`, `CornerRadius`, `Shadow`.
- Surfaces: `Frame::new().fill().stroke().corner_radius().inner_margin()`.
- Stateful buttons: response helpers that open `ui.scope`, set `visuals.widgets.inactive/hovered/active` fills and strokes, add the `Button`, and return the `Response`. Do not set a static `.fill()`/`.stroke()` unless the state is intentionally frozen.
- Disabled primary: `ui.add_enabled_ui(enabled, |ui| primary_button(ui, label))`; the helper checks `ui.is_enabled()` for sunken/faint styling.
- Nav tabs: scoped transparent selection fill/stroke, `Button::new(...).selected(selected)`, then paint the 2px underline with `ui.painter()`.
- Chips: scoped selection fill `accent_tint`, transparent selection stroke, `Button::new(...).selected(selected)`.
- Badges: `Frame` + `Margin` + `CornerRadius` + `Label` + `on_hover_text`; toned fill uses `Color32::from_rgba_unmultiplied`, neutral renders plain text.
- Table: `TableBuilder`, 30px rows, `Striped(false)`, `Layout::right_to_left` for Size, `ui.scope` to clear column dividers. Paint row dividers per rendered row inside the table body viewport; capture the header rect and paint its divider after the body.
- Selection text: inside the table scope, set `selection.stroke` to the text token so selected rows keep neutral labels.
- Search: `TextEdit::background_color(sunken)`, scoped widget strokes `NONE`, painted magnifier and keycap with `ui.painter()` after the field.
- Inspector: `horizontal_top` + `allocate_ui_with_layout` + `Frame` + `vertical` + `ScrollArea`.
- Stepper: `allocate_exact_size` + `painter.circle_filled` / `painter.text`.
- Modals: `egui::Modal::new(Id).frame(...).backdrop_color(...).show(ctx, ...)`.
- Notices: `notice(ui, Tone, text)` helper in `ui/mod.rs`.

## Do not

- No CSS, HTML, Tauri, browser tooling, or web fonts.
- No pure black or pure white surfaces in dark mode.
- No emoji as structural icons.
- No accent on non-interactive decoration. One documented exception exists: the `Accent` `PillTone` on startup Source/Scope, which needs a second muted family to separate `Machine` from `User` and `Task` from `Run`, on the same footing as the wizard's registry badge.
- No vertical grid lines in the app table. Dividers, hover, and selection carry rows.
- No zebra striping in the app or startup tables.
- No static outlines on ghost buttons, nav tabs, inactive chips, or badges.
- No dot-only status. Neutral values are text, not diamonds.
- No color-only status; no unlabeled checkbox.
- No blocking registry, filesystem, signature, or process calls in `App::ui`.
- No extra dependencies for icons, fonts, or layout.
