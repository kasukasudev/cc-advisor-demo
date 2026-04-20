# Architecture

## Component Diagram

```mermaid
flowchart LR
    U[User] -->|発言| CC[Claude Code]
    CC -->|起動時| SH[SessionStart Hook]
    SH -->|読込| MEM[Memory Files]
    SH -->|読込| HAN[HANDOFF.json]
    SH -->|読込| MIN[議事録]
    CC -->|発言受信| UPH[UserPromptSubmit Hook]
    UPH -->|キーワード検知| CTX[Context Inject]
    CC -->|応答生成| SK[Skill Auto-select]
    CC -->|編集時| PTH[PreToolUse Hook]
    PTH -->|違反検知| BLK[Block Edit]
    CC -->|応答終了| STH[Stop Hook]
    STH -->|検証| MIN2[議事録更新確認]
    STH -->|検証| HAN2[HANDOFF更新確認]
```

## Memory Hierarchy

```
~/.claude/projects/<project>/memory/
├── MEMORY.md               インデックス (一覧・1行フック・150文字以内)
├── user_*.json             ユーザー属性・価値観 (変化少)
├── feedback_*.json         フィードバック・ルール (応答前に必ず確認)
├── project_*.json          進行中プロジェクト (変化多)
└── reference_*.json        外部リソースへのポインタ
```

各メモリファイルはfrontmatterで name / description / type を持つ。
descriptionは「このメモリが何か」を1行で表現し、関連性判定の材料になる。

## Hook Points

| Hook | タイミング | 主な用途 |
|------|----------|---------|
| SessionStart | セッション開始 | リマインダー通知・状態把握フルコース起動 |
| UserPromptSubmit | 発言受信時 | 原則チェックリスト注入・キーワード強制読込 |
| PreToolUse | ツール実行前 | 違反検知ブロック (例: 議事録サイズ超過) |
| Stop | 応答終了時 | 議事録更新強制・HANDOFF更新強制 |

## Session Flow

### 軽セッション (雑談・短い質問)
1. MEMORY.mdインデックス確認
2. 明らかに関連するファイルだけ読む
3. 本題に即入る

### 中セッション (作業依頼)
1. 軽セッション全項目
2. HANDOFF.json読み込み (前回の続きか判断)
3. 関連memory追加読み込み
4. INPUT.json / IDEAS.jsonに新規追加確認

### 重セッション (朝イチ・本格セッション)
1. 現在時刻・カレンダーで空き時間算出
2. HANDOFF / INPUT / IDEAS / 議事録 読み込み
3. roadmap確認 (フォーカス・次タスク把握)
4. 外部リポ pull (他の個人プロジェクトからの学び取り込み)
5. 空き時間に収まるタスクプランを1案提示

## Why this works

- **継続性**: 議事録とHANDOFFで前回の文脈が消えない
- **規律**: Hookで意志力に依存しない強制力
- **自己更新**: 新情報をその場で保存するルールで、運用ルール自体も進化
- **個人最適化**: 忖度禁止・違和感があれば反論させる設計で、迎合ではなく対話になる
