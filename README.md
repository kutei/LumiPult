# LumiPult（ルミプルト）— 3D Stage Lighting Planner & DMX Console

**LumiPult（読み：ルミプルト）** は、3D ステージビジュアライザー・マルチユニバース DMX/Art-Net 出力・Per-Cue 時間変化エフェクト（Cue FX）・MIDI 入力・外部イベント連携プラグイン・AI MCP プランニングを統合したデスクトップ照明プランナー／コンソールです。

> 本リポジトリは **LumiPult の公式バイナリ配布および公開ドキュメント専用リポジトリ** です。

---

## ダウンロード（Releases）

最新の Windows / macOS 向けビルド済みバイナリは [GitHub Releases](https://github.com/kutei/LumiPult/releases) からダウンロードできます。

| プラットフォーム | 配布ファイル | 内容 |
| :--- | :--- | :--- |
| **Windows (x64)** | `LumiPult_<version>_x64-setup.exe` / `.msi` | LumiPult デスクトップアプリ（インストーラー） |
| **Windows (x64)** | `LumiPult-tools_<version>_windows-x64.zip` | `lumipult-mcp.exe`・プラグイン・`AGENTS.md` |
| **macOS** | `LumiPult_<version>_*.dmg` | LumiPult デスクトップアプリ（ディスクイメージ） |
| **macOS** | `LumiPult-tools_<version>_macos.tar.gz` | `lumipult-mcp`・プラグイン・`AGENTS.md` |

---

## 主な機能

- **3D Stage Viewport & Patch モード**: Blender 風ギズモ（`G`: Move / `R`: Rotate）・Unity 風数値スクラブ入力・マルチユニバース 512ch 占有マップ・パッチ表 CSV 出力
- **Program モード**: Groups / Locate / Highlight / Color & Position Palettes / Pan Fan・Cue List（`Update Selected` / `Record as New` / `+ New Empty`）・灯体グループ化 Manual Faders・フローティング DMX Output Sheet（ショートカット `D`）
- **Per-Cue Time-Varying Effects（Cue FX）**: 各 Cue に複数の時間変化エフェクト（Dimmer Wave / Breathe / Strobe / Sparkle / Rainbow / 2-Color Chase / Pan-Tilt Sweep / Circle / Figure-8 / Zoom Pulse）を格納し、Phase Spread・Symmetry（Center-Out 等）・BPM Tap・クロスフェード連動で再生
- **Live モード**: Master Cue Stack（`GO` / `BACK` / `PAUSE` / Momentary `Flash` / `Release L1`）・Art-Net 出力（既定 30Hz）・MIDI コントローラー直結・外部プラグイン連携（WebSocket 汎用プロトコル）
- **AI 照明プランニング（MCP Server）**: `lumipult-mcp` と同梱の [AGENTS.md](./AGENTS.md) により、AI エージェントと対話しながら 3D 照明プランの設計・検証・ライブ出力が可能（アプリ内 `Settings -> MCP Server` から設定 JSON を 1 クリックコピー）

---

## バージョニング方針

LumiPult は `v1.0.0` を起点にセマンティックバージョニングを採用しています：
- **Major (`X.0.0`)**: 新機能の追加
- **Minor (`x.Y.0`)**: 既存機能の改善・後方互換な機能拡張
- **Patch (`x.y.Z`)**: バグ修正・細部調整

変更履歴は [CHANGELOG.md](./CHANGELOG.md) を参照してください。
