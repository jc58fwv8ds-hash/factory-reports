# factory-reports

作業報告書の置き場です。対象は2つあります。

- **rem5** — llama.cpp を土台にした自作の推論エンジン最適化（Apple M5）。Saluki 27B の時代から、Qwen4-35B-A3B を Local Factory（自作のローカルLLMハーネスアプリ）のコーディング枠に組み込むまで。
- **M5 ISA 解析** — Apple M5 の GPU（G17）の機械語命令を、本番カーネルの実物と GPU 上の実行で読み解いた記録。

報告書は作業セッションが監督宛てに書いた原文のままです（フェーズ2報告書の1か所だけ、ローカルホスト名のアドレスを伏せています）。

## 報告書一覧

### rem5/
- `report-g4-iq2s-20261204.md` — G4 パイロット：iq2_s の T32 配置の再実装と実測（行列積単体で1行 −27%、8行 −9%）
- `report-rem5-qwen-phase1-20261205.md` — フェーズ1：Qwen4 の読み込み対応、基準測定、掘りリスト10件の結果（デコード 30.2→33.4 tok/s、プリフィル深い文脈で +30〜41%）
- `report-rem5-qwen-phase2-20261206.md` — フェーズ2：Local Factory への組み込み、受入検証（Qwen4 13/14 合格、Saluki 5/14）、公開までの記録

- `report-turbonax-20261215.md` — turbonax（int8 NAXカーネル）実測：プリフィルbf16比+5〜13%、デコードには効かず、既定経路に入れる価値なし

### m5-isa/
- `report-m5-exhaustive-20261206.md` — 4範囲の根こそぎ解析：本番命令・行列ユニット命令族・現行キュー・ランタイム層
- `report-m5-est16-20261207.md` — 推定のまま残っていた最後の16命令を、機械語を書き換えて GPU で実行する方法で全て確定

## コード

- Local Factory アプリ: https://github.com/jc58fwv8ds-hash/local-factory-for-mac/tree/rem5-qwen4
- rem5 本体（llama.cpp フォーク）: https://github.com/jc58fwv8ds-hash/llama.cpp
- rem5-serve: https://github.com/jc58fwv8ds-hash/rem5-serve

## Related repositories

- [local-factory-for-mac](https://github.com/jc58fwv8ds-hash/local-factory-for-mac) — local AI development tool
- [rem5-serve](https://github.com/jc58fwv8ds-hash/rem5-serve) — inference server for Qwen4-35B-A3B on Apple M5
- [m5-isa-tools](https://github.com/jc58fwv8ds-hash/m5-isa-tools) — M5 GPU instruction-set analysis tools
- [factory-reports](https://github.com/jc58fwv8ds-hash/factory-reports) — development reports, including failures
- [llama.cpp fork (rem5 branch)](https://github.com/jc58fwv8ds-hash/llama.cpp/tree/rem5) — M5-optimized inference engine source
