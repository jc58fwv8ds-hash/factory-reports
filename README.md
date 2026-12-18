# factory-reports

作業報告書の置き場です。対象は4つあります。

- **rem5** — llama.cpp を土台にした自作の推論エンジン最適化（Apple M5）。Saluki 27B の時代から、Qwen4-35B-A3B を Local Factory（自作のローカルLLMハーネスアプリ）のコーディング枠に組み込むまで。
- **M5 ISA 解析** — Apple M5 の GPU（G17）の機械語命令を、本番カーネルの実物と GPU 上の実行で読み解いた記録。
- **Local Factory** — ハーネスアプリ本体のGUI再設計、安全境界、公開出口、機能削除の記録。
- **Personal Memory** — Factory産の録音書き起こしアプリの経路一本化と全件書き直しの記録。

初期の報告書（rem5／M5 ISA）は作業セッションが監督宛てに書いた原文のままです（フェーズ2報告書の1か所だけ、ローカルホスト名のアドレスを伏せています）。これは一般向けに書き直した文書ではなく、失敗・引退判断を含む作業記録の公開です。文脈なしに製品の主張として読まないでください。supervision 記録の削除は履歴の改変になるため未実施で、位置づけの明示で対応します。2026-12-15分は当日の作業記録から整備した要約報告書で、「完了」と「未検証・判断待ち」を分けて書いています。

## 索引（日付順）

| 日付 | 報告書 | 要旨 |
|---|---|---|
| 2026-12-04（金） | [rem5/report-g4-iq2s-20261204.md](rem5/report-g4-iq2s-20261204.md) | G4パイロット：iq2_s の T32 配置の再実装と実測（行列積単体で1行 −27%、8行 −9%） |
| 2026-12-05（土） | [rem5/report-rem5-qwen-phase1-20261205.md](rem5/report-rem5-qwen-phase1-20261205.md) | フェーズ1：Qwen4 の読み込み対応、基準測定、掘りリスト10件（デコード 30.2→33.4 tok/s、プリフィル深い文脈で +30〜41%） |
| 2026-12-06（日） | [rem5/report-rem5-qwen-phase2-20261206.md](rem5/report-rem5-qwen-phase2-20261206.md) | フェーズ2：Local Factory への組み込み、受入検証（Qwen4 13/14 合格、Saluki 5/14）、公開までの記録 |
| 2026-12-06（日） | [m5-isa/report-m5-exhaustive-20261206.md](m5-isa/report-m5-exhaustive-20261206.md) | 4範囲の根こそぎ解析：本番命令・行列ユニット命令族・現行キュー・ランタイム層 |
| 2026-12-07（月） | [m5-isa/report-m5-est16-20261207.md](m5-isa/report-m5-est16-20261207.md) | 推定のまま残っていた最後の16命令を、機械語を書き換えて GPU で実行する方法で全て確定 |
| 2026-12-15（火） | [factory/report-factory-gui-redesign-20261215.md](factory/report-factory-gui-redesign-20261215.md) | GUI再設計：モックv2通りの全体作り直しと演出・色味修正（最終承認は未了、演出2点は未実証） |
| 2026-12-15（火） | [factory/report-factory-safety-github-helper-20261215.md](factory/report-factory-safety-github-helper-20261215.md) | OpenSky由来の安全境界2点、GitHub push機能（中核実装・実地確認未了）、補助Mac削除（未マージ） |
| 2026-12-15（火） | [personal-memory/report-personal-memory-20261215.md](personal-memory/report-personal-memory-20261215.md) | Personal Memory一本化（VAD→話者分離→Cohere、Haasは裏取り専用）と14日分513チャンク全件書き直し（耳確認・検索目視は未了） |
| 2026-12-15（火） | [rem5/report-turbonax-20261215.md](rem5/report-turbonax-20261215.md) | turbonax（int8 NAXカーネル）実測：プリフィル bf16比 +5〜13%、デコードには効かず、既定経路に入れる価値なし |

## 分類別

### rem5/
- [report-g4-iq2s-20261204.md](rem5/report-g4-iq2s-20261204.md)
- [report-rem5-qwen-phase1-20261205.md](rem5/report-rem5-qwen-phase1-20261205.md)
- [report-rem5-qwen-phase2-20261206.md](rem5/report-rem5-qwen-phase2-20261206.md)
- [report-turbonax-20261215.md](rem5/report-turbonax-20261215.md) — int8行列ユニット経路の先行事例実測。関連: [M5 ISA根こそぎ解析](m5-isa/report-m5-exhaustive-20261206.md)

### m5-isa/
- [report-m5-exhaustive-20261206.md](m5-isa/report-m5-exhaustive-20261206.md)
- [report-m5-est16-20261207.md](m5-isa/report-m5-est16-20261207.md)

### factory/
- [report-factory-gui-redesign-20261215.md](factory/report-factory-gui-redesign-20261215.md)
- [report-factory-safety-github-helper-20261215.md](factory/report-factory-safety-github-helper-20261215.md)

### personal-memory/
- [report-personal-memory-20261215.md](personal-memory/report-personal-memory-20261215.md)

## コード

- Local Factory アプリ（現在の開発・実測）: https://github.com/jc58fwv8ds-hash/local-factory-for-mac/tree/harness-remote-phase2 （既定ブランチ main は古い。rem5-qwen4 は別系統）
- rem5 本体（llama.cpp フォーク）: https://github.com/jc58fwv8ds-hash/llama.cpp
- rem5-serve: https://github.com/jc58fwv8ds-hash/rem5-serve

## Related repositories

- [local-factory-for-mac](https://github.com/jc58fwv8ds-hash/local-factory-for-mac) — local AI development tool
- [rem5-serve](https://github.com/jc58fwv8ds-hash/rem5-serve) — inference server for Qwen4-35B-A3B on Apple M5
- [m5-isa-tools](https://github.com/jc58fwv8ds-hash/m5-isa-tools) — M5 GPU instruction-set analysis tools
- [factory-reports](https://github.com/jc58fwv8ds-hash/factory-reports) — development reports, including failures
- [llama.cpp fork (rem5 branch)](https://github.com/jc58fwv8ds-hash/llama.cpp/tree/rem5) — M5-optimized inference engine source

## ライセンス

私たち自身の報告書は MIT License（`LICENSE` 参照）です。引用した第三者資料・モデル・ツールの権利は各権利者に帰属します。
