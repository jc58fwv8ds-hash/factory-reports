# Local Factory 安全境界・GitHub push機能・補助Mac削除 報告（2026-12-15（火））

同日に実施した3件をまとめる。いずれも「完了」と「未検証・判断待ち」を分けて記す。

## 1. OpenSky由来の安全境界2点
リポジトリ・モデル台帳（全161項目・16カテゴリ）を確認し、生かせるものとして OpenSky の安全境界2点を Local Factory へ実装した。OpenSky自体は実コード確認の結果、主経路がクラウドで有料API不使用・ローカル稼働の線の外にあるため製品としては採用なし。安全境界の考え方だけを取り込んだ。

- コミット `511f236`、対象テスト12件合格、push済み。
- モデル接続先はローカル固定。環境変数経由のクラウドURLや外部リダイレクトを送信前に遮断する。
- 推測座標クリックは自動実行せず、承認必須＋アクセシビリティ要素で検証してから押す。
- 実際に穴が空いていた（＝従来は遮断できていなかった）。

台帳の他の項目は、SelfForge＝受け入れチェックで既に実装済み、C2S＝論文のみ、Fish Audio ATD＝ライセンス表記なし、Mecari＝将来候補、YASAKANIの編集コピー下書き＝ngram併用で実現済み、anydoc／Stockmark-OCR＝保留、と整理した。

## 2. GitHub push機能（Factory産アプリの公開出口）
Factoryで作成したアプリをGitHubへpushする機能が必要、という同日の決定を受けて設計・実装した。

- ヘッドレス中核は実装済み（コミット `4c04d23`）。`GIT_TERMINAL_PROMPT=0` により不可視プロンプトで固まらない。
- GUIボタンは配置案まで：プロジェクト画面「04 完成」セル内最下段に文字だけの直角ボタン「GitHubへ公開」。制作中は出さない。確認シートでリポジトリ名（編集可・名前検証つき）、公開範囲（既定private、変更は明示操作のみ）、秘密ファイル走査（`.env*`・鍵ファイルがあれば中止し該当を伏字表示）、認証状態（`gh auth status` の可否のみ、Factoryはトークンを要求しない）を見せる。既存originがある場合は通常の `git push`、GitHub以外のoriginは拒否、force pushなし。
- **未達**：Macの `gh` が未認証のため、実リポジトリ作成の実地確認は未実施。一度 `gh auth login` を済ませれば確認できる。GUIボタンの実装はGUI作業の再開時。

## 3. 補助Mac（HelperNode）削除
期待外れだった補助Mac機能を削除した（削除方針は2026-12-10決定、同日実行承認）。

- ブランチ `remove-helper-mac` で実施し push 済み。HelperNode関連ファイルと参照は全て除去、残存参照0件、ビルド成功、テストは既存失敗1件のみ。
- **残件**：`rem5-qwen4` へ未マージ（マージ判断待ち）。補助Mac側のアカウント・鍵の後始末も残っている。

## 関連
- [索引（README）](../README.md)
- [GUI再設計（同日）](report-factory-gui-redesign-20261215.md)
- [Personal Memory 一本化・全件書き直し（同日）](../personal-memory/report-personal-memory-20261215.md)
- [turbonax実測（同日）](../rem5/report-turbonax-20261215.md)
- コード: https://github.com/jc58fwv8ds-hash/local-factory-for-mac
