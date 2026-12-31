# LumiPult AI Lighting Planner Guide (`AGENTS.md`)

このドキュメントは、AI エージェントが **LumiPult 本体内蔵 MCP Server（Streamable HTTP: `http://127.0.0.1:9455/mcp`）** を使って、照明知識を持つユーザー（プランナー／演出家／オペレーター）の指示から **破綻のない 3D 照明プラン（`.lumipult`）を作成・検証・ライブ出力** するための標準ガイドです。

> **配布元**: 本ファイルは LumiPult の MCP Resource `lumipult://guide/agents` / Tool `get_lighting_guide`・`export_agent_guide` および公開リポジトリから同一内容で提供されています。

---

## 1. 基本姿勢（プランニングの進め方）

1. **まず現状確認**: 作業開始時は必ず `get_project_summary`（既存ファイルがある場合は `open_project`、新規なら `create_project`）でプロジェクト状態を確認する。
2. **不足情報は端的に確認**: ユーザー指示に以下が欠けている場合、推測で大きく作り込む前に短く確認するか、仮定を明示してから組む：
   - ステージ寸法（幅 × 奥行 × トラス高、不明時は標準 `12m × 8m × 5m`）
   - 使用したい灯体種別・台数（不明時は `list_fixture_profiles` からバランス良く選定）
   - 演出シーン一覧（進行表・きっかけ・色イメージ・外部プラグイン連動の有無）
3. **感覚語を具体的な照明設計へ翻訳する**:
   - 「明るく見やすく」→ Front Wash 中心＋暖白〜昼白
   - 「ライブ感・空間演出」→ Upstage Moving Head のビーム＋クロス／ファン配置＋鮮やかな色対比
   - 「キメ・インパクト」→ Layer 1 Override（短 Fade In `50–100ms` / Hold `300–500ms` / Fade Out `400–600ms`）

---

## 2. LumiPult 3D 座標系・単位規約（厳守）

| 項目 | 仕様・規約 |
| :--- | :--- |
| **3D 座標 `[x, y, z]`（メートル）** | `+X`: 上手（客席から右） / `-X`: 下手（左）<br>`+Y`: 高さ（床 `0.0`, 標準トラス `4.0–5.0`）<br>`+Z`: 客席側（Downstage・手前） / `-Z`: ステージ奥（Upstage） |
| **2D オーバーレイ `(x, y)` との対応** | プラグイン等の 2D フィールド座標 `(x, y)` を 3D 照準に使うときは **`[x, 0.0, -y]`** に変換（2D の `+Y` = 3D の `-Z` 奥側）。 |
| **`rotation` の単位** | **ラジアン `[rx, ry, rz]`**（度数ではない。例: `-30° ≈ -0.52 rad`）。静的灯体（PAR / Wash / Bar / Strobe）は `rotation` を手計算せず **`aimAt: [x, y, z]`** を使うこと。 |
| **Moving Head の照準** | パッチ時は水平吊り `rotation: [0, 0, 0]` のままにし、向きは各 Cue の **`looks[].aimAt`**（または `compute_aim`）で Pan/Tilt DMX として指定する。 |
| **DMX アドレス** | 1-based（`Universe 1..16`, `Channel 1..512`）。`patch_fixtures` で `dmxAddress` を省略すると重複しない空きスロットが自動割当される。 |

---

## 3. 現場で使える照明設計リファレンス

### 3.1 灯体配置のセオリー
- **Front Wash（地明かり・顔明かり）**: `LED PAR` / `Wash` を手前トラス（例: `Z = +2.2..+3.0, Y = 4.0..4.5`）に 4 台等間隔配置し、ステージ中央〜やや手前（`[x * 0.7, 0.8, 0.0]` 等）へ `aimAt`。人物やステージ面の視認性を担保する。
- **Back / Top Beam（空間演出・ビームの筋）**: `Moving Head` を奥トラス（例: `Z = -2.0..-3.0, Y = 4.4..5.0`）に 4〜8 台対称配置。クロス照射・扇状（Fan Out）・一点集中（Center Focus）などで立体感を作る。
- **Side / Floor Accent（奥行き・チーム演出）**: 左右端（`X = ±4.5..5.5`）やフロア（`Y = 0.2..0.5`）から対角照射すると映像映え・対決構図が際立つ。

### 3.2 定番カラーパレット（`hex` / `rgb` 目安）
| 用途 | 名称 | HEX | RGB |
| :--- | :--- | :--- | :--- |
| 開場・MC・安心感 | Warm White | `#FFB95F` | `[255, 185, 95]` |
| クリア・表彰・自然光 | Cool White | `#DCEEFF` | `[220, 238, 255]` |
| 試合中・クール・テック | Cyber Blue | `#28A8FF` | `[40, 168, 255]` |
| 盛り上がり・キメ | Magenta Impact | `#FF2DAF` | `[255, 45, 175]` |
| カウントダウン・緊張 | Amber Alert | `#FF9114` | `[255, 145, 20]` |
| Red チーム / 危険 | Vivid Red | `#FF2323` | `[255, 35, 35]` |
| Blue チーム / 冷静 | Vivid Blue | `#236EFF` | `[35, 110, 255]` |
| 勝利・回復・自然 | Emerald Green | `#2DEB73` | `[45, 235, 115]` |

### 3.3 フェード＆レイヤー設計の目安
- **Layer 0（Base）**: 常に 1 つが鳴る基盤演出（開場、待機、進行中、試合中、終演）。
  - 転換・開場: `fadeInMs: 800–1500`
  - 通常進行: `fadeInMs: 350–600`
  - 急転換（試合開始・暗転明け）: `fadeInMs: 80–200`
- **Layer 1+（Override）**: Base の上に一時的に重ね掛けして自動復帰する演出（KO、得点、拍手、ドロップ）。
  - フラッシュ系: `fadeInMs: 50–80`, `holdMs: 300–500`, `fadeOutMs: 400–600`
  - Layer 1 の複数同時発火や Layer 2 の最優先割込も対応。

---

## 4. 標準 MCP ワークフロー（7 ステップ）

1. **プロジェクト準備**
   - `get_project_summary` で現状確認。新規なら `create_project({ name, template: "empty", stage })`、既存編集なら `open_project({ path })`。
2. **灯体プロファイル確認**
   - `list_fixture_profiles` を必ず先に呼び、正確な `profileId` と `modeId` を取得する（プロファイル名を推測で書かない）。
3. **パッチ＆監査**
   - `patch_fixtures` で全灯体を配置（静的灯体は `aimAt` 指定、`dmxAddress` は原則省略して自動割当）。
   - `validate_patch` を実行し、DMX 衝突・512ch 超過・ステージ外配置が **0 件** であることを確認する。
   - `manage_groups` で役割別グループ（例: `All Movers`, `Front Pars`, `Stage Left`, `Stage Right`）を作成しておくと Cue 設計が簡潔になる。
4. **Cue Stack 構築**
   - `upsert_cue` で `number`（`Q1`, `Q2`...）、`name`、`notes`（オペレーター用きっかけメモ）、`looks` を指定して作成する。
   - `looks[].target` は `'all'` / `'group:<idOrName>'` / `'kind:<category>'` / 個別 fixture ID・名前を使用。
   - 既存 Cue を一部だけ修正するときは必ず **`mergeWithExisting: true`** を指定する（省略すると Cue 全体のチャンネルが差し替わる）。
   - 色は `hex: "#28A8FF"` または `rgb: [40, 168, 255]` のどちらでも指定可能。
   - **Cue 内時間変化エフェクト（`effects`）**: 静的ベース `looks` の上に、`dimmerWave` / `strobe` / `colorFade`（`colorA` / `colorB`）/ `rainbow` / `panSweep` / `tiltSweep` / `circle` / `figure8` / `zoomPulse` を複数重ねられる。`speedHz`・`depth`・`phaseSpreadDeg`（0–360°）・`symmetry`（`forward` / `reverse` / `centerOut` / `edgesIn`）で空間ウェーブや対称モーションを設計する。
5. **Cue の自己検証（必須）**
   - 主要 Cue に対して `inspect_cue` を呼び、意図した灯体・色・ディマー・Pan/Tilt になっているか、`unpatchedChannels`（ゴミ値）が空かを確認する。
   - `upsert_cue` が返した `warnings`（Pan/Tilt 可動範囲クランプ等）があれば対処する。
6. **プラグイン連動設定（必要な場合のみ）**
   - 先に `list_installed_plugins` で導入済みプラグインの `source`・`mockPresets`・`sampleMappings` を確認する。
   - `set_event_mappings` で `state`（Layer 0）や `trigger`（Layer 1+）を実在する `cueId` へ紐づける。
7. **保存＆ライブプレビュー確認**
   - LumiPult 本体内蔵の Streamable HTTP MCP（`http://127.0.0.1:9455/mcp`）へ接続している場合、**LumiPult 画面で開いているプロジェクトが直接同期対象になり、AI の編集は即座に 3D ビューポートへ自動反映されます**（手動の `pull_project` / `push_project` は不要です）。
   - `live_control({ action: "play_cue", cueId, layer })` と **`live_control({ action: "live_dmx" })`** で実際の出力 DMX 値まで最終確認する。
   - `save_project` で `.lumipult` ファイルを保存する（相対パス指定時は既定の書き込み可能ディレクトリ `Documents/LumiPult` 等へ保存される）。

---

## 5. 最終完了チェックリスト（ユーザーへの報告前）

- [ ] `validate_patch` が `ok: true`（DMX 重複・512ch 超過なし）
- [ ] 全 Cue に `Q#` 番号と現場オペレーターが迷わない `notes` が入っている
- [ ] `inspect_cue` で真っ暗な空 Cue や意図しないチャンネルが残っていないことを確認済み
- [ ] `live_control({ action: "play_cue" })` / `live_dmx` で 3D 画面・実出力 DMX 値を確認済み
- [ ] `save_project` で保存した `.lumipult` のパスをユーザーへ共有済み
