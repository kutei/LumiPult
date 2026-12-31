# Changelog

All notable releases of **LumiPult** are documented in this file.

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
