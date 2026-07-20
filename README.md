# みどりの予約（高齢者にやさしい病院予約支援サービス）

少子高齢化社会における地域医療アクセスの課題を、デザイン思考とデジタル技術で解決する企画・プロトタイプ一式。
架空の自治体「みどり市役所 健康福祉部 高齢福祉課」への企画提案という体裁で作成している。

## このリポジトリの中身

```
.
├── prototype/            プロトタイプ（動くデモ）
│   └── index.html
├── docs/                  仕様書・設計ドキュメント
│   ├── spec.md            機能仕様書（UC01・UC04）
│   └── diagrams/          画面遷移図・クラス図・システム構成図
│       ├── screen-flow.svg
│       ├── extensible-nav.svg
│       ├── system-architecture.svg
│       └── class-diagram.md
└── presentation/          企画書・発表資料
    ├── proposal_draft_v1.pptx
    └── proposal_city_submission_v2.pptx
```

## プロトタイプの動かし方

`prototype/index.html` をブラウザで直接開くだけで動作する（ビルド不要）。

1. このリポジトリをクローンする
2. `prototype/index.html` をダブルクリックしてブラウザで開く
3. 画面右（スマホ幅で見る場合は下部）の「発表用デモ操作」パネルから、
   代替シナリオ・例外・カレンダー連携ON/OFF・待ち時間シミュレーションなど
   各パターンを切り替えて確認できる

GitHub Pagesを有効にすれば、クローンしなくてもURLだけで動作確認できる
（Settings → Pages → Branch を指定 → `prototype/index.html` にアクセス）。

## 対象範囲（現時点）

- UC01 診察予約をする（本人確認〜予約完了・カレンダー連携込み）
- UC04 待ち時間を確認する（簡易シミュレーション）

UC03（予約キャンセル）・UC05（通知受信）は、ホーム画面のナビゲーションに
拡張の枠だけ用意した状態（`docs/diagrams/extensible-nav.svg` 参照）。

## ドキュメント

- [機能仕様書](docs/spec.md)
- [画面遷移図（UC01）](docs/diagrams/screen-flow.svg)
- [拡張可能なナビ構造図](docs/diagrams/extensible-nav.svg)
- [システム全体構成図](docs/diagrams/system-architecture.svg)
- [クラス図（データモデル）](docs/diagrams/class-diagram.md)
- [企画提案書（自治体提出版）](presentation/proposal_city_submission_v2.pptx)

## 設計方針（プロトタイピングで意識したこと）

- 1画面につき1つの決定。「つぎへ」ボタンは常に画面下部の同じ位置に固定
- 進捗（あと何ステップか）を、カスタマージャーニーマップの「歩み」を
  モチーフにした足跡アイコンの進捗バーで常に表示
- 誤操作を招く自動遷移を避け、選択→確認→次へ、の順を徹底
- 待ち時間の計算やカレンダー連携など、裏側のロジックが必要な部分は
  プロトタイプ上ではシミュレーション（発表者が操作するデモパネル）で
  再現し、実際の実装は本番のバックエンドAPI側に置く前提で設計
  （詳細は `docs/spec.md` の「実現可能性」節を参照）

## 今後の展開

- UC03（予約キャンセル）・UC05（通知受信）の追加
- 複数病院の待ち時間・空き状況を横断的に比較できる画面の追加
- 各病院の予約・受付システムとの連携方式の段階的な検証
  （手動入力 → ファイル連携 → API連携）
