# LumiPult（ルミプルト）— 3D Stage Lighting Planner & DMX Console

**LumiPult（読み：ルミプルト）** は、3D ステージビジュアライザー・マルチユニバース DMX/Art-Net 出力・Per-Cue 時間変化エフェクト（Cue FX）・MIDI 入力・外部イベント連携プラグイン・AI MCP プランニングを統合したデスクトップ照明プランナー／コンソールです。

> 本リポジトリは **LumiPult の公式バイナリ配布および公開ドキュメント専用リポジトリ** です。

---

## ダウンロード（Releases）

最新の Windows / macOS 向けビルド済みバイナリは [GitHub Releases](https://github.com/kutei/LumiPult/releases) からダウンロードできます。

| プラットフォーム | 配布ファイル | 内容 |
| :--- | :--- | :--- |
| **Windows (x64)** | `LumiPult_<version>_x64-setup.exe` / `.msi` | オールインワン・インストーラー（LumiPult 本体＋内蔵 Streamable HTTP MCP＋標準プラグイン同梱） |
| **macOS** | `LumiPult_<version>_*.dmg` | オールインワン・ディスクイメージ（LumiPult 本体＋内蔵 Streamable HTTP MCP＋標準プラグイン同梱） |
| **補助アーカイブ（任意）** | `LumiPult-tools_<version>_windows-x64.zip` / `macos-*.tar.gz` | プラグイン単体バイナリ・`AGENTS.md`（単体利用向け） |

---

## 主な機能

- **3D Stage Viewport & Patch モード**: **356 機種・37 メーカー**の組み込み灯体ライブラリ、外部灯体インポート（**OFL `.json` / GDTF `.gdtf`・`.xml` / QLC+ `.qxf`** ドラッグ＆ドロップ対応）、GUI **Custom Fixture Editor**、Blender 風ギズモ（`G`: Move / `R`: Rotate）・Unity 風数値スクラブ入力・マルチユニバース 512ch 占有マップ・パッチ表 CSV 出力
- **Program モード**: Feature Bank タブ（`All` / `Pos` / `Color` / `Beam` / `Ctrl`）・**Pro Color Picker（HSV/色温度/CMY/カラーホイール/マルチセル 2 色グラデーション対応）**・**Pan/Tilt XY Pad**・Raw Channel List・Groups / Locate / Highlight / Palettes / Pan Fan・Cue List（`Update Selected` / `Record as New` / `+ New Empty`）・灯体グループ化 Manual Faders・フローティング DMX Output Sheet（ショートカット `D`）
- **Per-Cue Time-Varying Effects（Cue FX）**: 各 Cue に複数の時間変化エフェクト（Dimmer Wave / Breathe / Strobe / Sparkle / Rainbow / 2-Color Chase / Pan-Tilt Sweep / Circle / Figure-8 / Zoom Pulse）を格納し、Phase Spread・Symmetry（Center-Out 等）・BPM Tap・クロスフェード連動で再生
- **Live モード**: Master Cue Stack（`GO` / `BACK` / `PAUSE` / Momentary `Flash` / `Release L1`）・Art-Net 出力（既定 30Hz）・MIDI コントローラー直結・外部プラグイン連携（WebSocket 汎用プロトコル）
- **AI 照明プランニング（内蔵 Streamable HTTP MCP Server）**: 外部バイナリ不要で `http://127.0.0.1:9455/mcp` へ URL 1 行で接続可能。同梱の [AGENTS.md](./AGENTS.md) ガイドと画面プロジェクトのリアルタイム双方向同期により、AI エージェントと対話しながら 3D 照明プランの設計・検証・ライブ出力が行えます（アプリ内 `Settings -> MCP Server` から 1 クリックコピー）

---

## バージョニング方針

LumiPult は `v1.0.0` を起点にセマンティックバージョニングを採用しています：
- **Major (`X.0.0`)**: 新機能の追加
- **Minor (`x.Y.0`)**: 既存機能の改善・後方互換な機能拡張
- **Patch (`x.y.Z`)**: バグ修正・細部調整

変更履歴は [CHANGELOG.md](./CHANGELOG.md) を参照してください。

---

## クレジット・商標表記

- Art-Net™ Designed by and Copyright Artistic Licence Engineering Ltd
- 組み込み灯体ライブラリの一部（333 機種）は [Open Fixture Library (OFL)](https://open-fixture-library.org/) プロジェクトのデータを利用しています（[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)・各灯体の著作者情報は同梱の `data/fixture-library.json` および `data/ATTRIBUTION.md` に保持しています）。
- 本ソフトウェアおよび灯体ライブラリに記載されている各社名・製品名は、それぞれの所有者の商標または登録商標です。
