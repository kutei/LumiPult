# Changelog

All notable releases of **LumiPult** are documented in this file.

## [v3.0.0]

### New Features
- **Canonical Fixture Profile v2 & 356 Built-in Fixtures (37 Manufacturers)**:
  - Expanded built-in catalog to **356 fixture profiles** across 37 manufacturers (333 normalized Open Fixture Library profiles under CC BY 4.0 + 8 STAGE EVOLUTION + 15 Generic reference profiles), complete with physical dimensions, beam angles, 16-bit Pan/Tilt fine channels, CMY, Shutter/Strobe/ColorWheel/Gobo/Prism ranges, and multi-cell definitions.
  - Bundled `data/ATTRIBUTION.md` alongside `data/fixture-library.json` inside desktop installers.
- **External Fixture Import Hub & Custom Fixture Editor**:
  - Drag-and-drop or browse to import **OFL (`.json`)**, **GDTF 1.1/1.2 (`.gdtf` / `description.xml`)**, **QLC+ (`.qxf`)**, and LumiPult Native profiles with a full **Import Preview Modal** (mode inspection, channel role diagnostics, and App-wide User Library vs Project-only scope).
  - Built-in **Custom Fixture Editor** modal to author, clone, and edit custom fixture definitions with multiple DMX modes, channel ranges, and physical metadata; non-built-in profiles used on stage are automatically embedded in `.lumipult` (`customProfiles`) for 100% portability.
  - Added MCP tools for fixture profile import and custom profile authoring with CMY/shutter compilation.
- **Pro Lighting Programmer Upgrade**:
  - Added **Feature Bank Tabs** (`All` / `Pos` / `Color` / `Beam` / `Ctrl`) for rapid attribute navigation.
  - Added **ProColorPicker** (2D HSV color picker, color temperature / CTO, RGB/CMY automatic conversion, UV/Lime/White/Amber sliders), **ColorWheelDisc** visual wheel selector, and **Multi-Cell Target Bar** (`All` / `1..N` / `Odd` / `Even` / 2-color `Gradient A→B`).
  - Added interactive **Pan/Tilt XY Position Pad**, Optics controls (`Zoom` / `Focus` / `Iris` / `Frost` / `Gobo` / `Prism` with live 3D beam feedback), and **Raw Channel List** for direct access to every channel in any fixture mode.
- **Unsaved Changes Guard & Prominent Document Status**:
  - Added standard 3-button **Unsaved Changes** confirmation modal (`Don't Save` / `Cancel` / `Save & Close` or `Save & Continue`) on window close (Tauri native `onCloseRequested` + browser `beforeunload`), `New Empty Stage`, `Load Starter Stage`, and `Open .lumipult` (`Ctrl+O`).
  - Added a centered high-contrast **Document Status Pill** in the top menu bar (zero impact on main panel layout) with amber `Unsaved` highlight & 1-click `Save · Ctrl+S` button, plus live OS window title synchronization (`● <filename> — LumiPult`).

### Improvements & Bug Fixes
- **Unified Dark Console Scrollbars**: Applied `color-scheme: dark` and consistent 8px translucent capsule dark scrollbars across all panels, tables, modals, and popovers.
- **Art-Net & Open Fixture Library Attribution**: Added official Artistic Licence Art-Net™ credit in documentation and in-app `Settings -> DMX Universes & Art-Net`, plus Open Fixture Library CC BY 4.0 attribution.
- Fixed a React 19 / Zustand infinite re-render bug when creating a new empty stage (`New Empty Stage`) with empty `groups`/`palettes`.

## [v2.0.0]

### New Features
- **Built-in Streamable HTTP MCP Server (`http://127.0.0.1:9455/mcp`)**: Embedded MCP JSON-RPC 2.0 server directly inside LumiPult Desktop — connect AI clients with a single URL (no external binary setup required).
- **Live Bidirectional MCP ↔ UI Project Sync**: AI agents read the exact currently open project (including unsaved UI edits via `GET /api/project` / embedded `/mcp`) and every mutation reflects live in the 3D viewport and 30Hz DMX engine automatically.
- **All-in-One Desktop Installers & Multi-Root Plugin Discovery**: Windows (`.exe` / `.msi`) and macOS (`.dmg`) installers now bundle built-in plugins (`lumipult-plugin-attracts`) and fixture data out of the box, while also scanning the user plugins folder (`<app_data_dir>/plugins`) with user override precedence.

### Improvements & Bug Fixes
- **Event Mapping Matrix (Multi-AND Conditions & `Hold (ms)`)**:
  - Fixed an issue where only `conditions[0]` was displayed and editing it silently erased conditions `[1..]`. All AND conditions are now displayed with `IF`/`AND` badges and support non-destructive editing, `+ AND` addition, and per-condition `×` removal.
  - Trigger rules with 0 conditions (`conditions: []`) now clearly show `条件なし` instead of a dummy `phase == ""` input.
  - Added `Hold (ms)` viewing and editing directly in the matrix for Layer 1+ Override rules (showing target Cue defaults as placeholder).
- **Cue FX Studio — Searchable Target Picker**:
  - Replaced flat group pill buttons in the Cue FX header with a compact `Targets` summary trigger + upward-opening searchable **Target Picker** popover, fixing header text overlap with many groups and scaling cleanly to large group lists.
  - Added individual fixture checkboxes inside the picker and preserved each group's defined fixture ordering (e.g., clockwise ring chases).
- **Writable Default Projects Directory**: Separated relative `.lumipult` save targets (`Documents/LumiPult` in installed builds) from read-only bundled resource directories so AI `save_project` calls never fail with permission errors.
- **Simplified `Settings -> MCP Server` UI**: Streamlined setup to 1-click Streamable HTTP `mcpServers JSON` / `URL Only` copy and writable default save folder display.

## [v1.0.0]

### Highlights
- **3D Stage Lighting Planner & DMX Engine**: Real-time multi-universe (up to 16 × 512ch) DMX mixer running at 30Hz default tick rate with Art-Net UDP output and hardware MIDI CC input.
- **Unified 2-Column Workspace**: Persistent 3D Stage Viewport with zero-shift mode switching (`Patch` / `Program` / `Live`), full-height resizable right inspector, 4K/HiDPI scaling, and Studio Work Light control.
- **Patch Mode**: Multi-manufacturer Fixture Library, Blender-style 3D Transform Gizmo (`G`/`R`), scrubbable XYZ/Rotation controls, DMX overlap checker, and CSV Patch Sheet export.
- **Program Mode & Cue FX Studio**:
  - Fixture Groups, Locate, Highlight preview, Color/Position Palettes, RGBW/RGBWA White & Amber LED control.
  - Cue List with `Update Selected` / `Record as New` / `+ New Empty`, Manual Faders grouped by fixture with live DMX sync, and non-modal floating DMX Output Sheet (`D`).
  - **Per-Cue Time-Varying Effects (Cue FX)**: Multi-FX stack per Cue (`Dimmer Wave`, `Breathe`, `Strobe`, `Sparkle`, `Rainbow`, `2-Color Chase`, `Pan/Tilt Sweep`, `Circle`, `Figure-8`, `Zoom Pulse`) with Phase Spread, Symmetry (`→` / `←` / `↔` / `→←`), BPM Tap, and seamless crossfade/L1 weight integration.
- **Live Mode & Extensible Plugin Host**: Master Playback Console (`GO` / `BACK` / `PAUSE` / Momentary `Flash` / `Release L1`), Event Mapping Matrix, and external 2-process plugin bridge (including `lumipult-plugin-attracts` with configurable 3D field placement).
- **MCP Server (`lumipult-mcp`) & Settings UI**: Full AI lighting planning workflow, `AGENTS.md` distribution, and built-in `Settings -> MCP Server` bridge management panel.
- **Native Desktop Integration**: OS-native Open/Save/Save As file dialogs and official multi-resolution LumiPult icons.
