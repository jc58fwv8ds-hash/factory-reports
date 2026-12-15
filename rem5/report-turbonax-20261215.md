# turbonax（int8 NAXカーネル）実測報告（2026-12-15（火））

## 対象
turbonax（https://github.com/davidtai/turbonax）— Apple M5 GPU行列ユニット（NAX）向けint8/bf16 GEMMカーネル集。rem5で将来の掘り候補として残していたint8行列ユニット経路の先行事例として実測した。

## 条件
- M5無印・32GB（arch `applegpu_g17g`）。turbonaxのチューニング表は全行M5 Ultra（`applegpu_g17d`）専用で、この機体はfallback設定になる。README自身も「Only the M5 Ultra was measured」と明記。
- turbonaxはsdkモジュールを同梱せず、Zig 0.17＋MLX/mlx-c＋消費者側sdkが必須で、そのままではビルド不可。そのため方式（Metal Performance Primitives `matmul2d`、int8×int8→int32累積）をMLXのmetal_kernelで再現し、同形状で実測した。正確性はfloat参照とmaxerr=0（完全一致）。

## 実測（中央値、ウォーム）

| 形状 | MLX bf16 | MLX q8 | int8 NAX（matmul2d再現） |
|---|---:|---:|---:|
| M512 N8192 K2048 | 13.24 TFLOPS | 12.19 | **14.71 TOPS** |
| M4096³ | 15.31 | 13.57 | **17.27 TOPS** |
| M8192 N8192 K2048 | 15.95 | 14.23 | **16.81 TOPS** |
| M64 N8192 K2048 | — | — | 3.31 TOPS |

プリフィル（大M）ではint8 NAXがbf16比+5〜13%。rem5の実効11.60 TFLOPSに対して天井自体は約17 TOPSまで上がる余地はあるが、Ultra公表値のような桁違いの差は無印M5では出ない。int8:bf16比もUltraの約1.83倍に対し無印では約1.1倍で、行列ユニットのint8優位はこの機体では小さい。

## デコードへの影響
デコード側（M1〜8）は帯域律速で、int8 NAXは最小タイルのため小Mでは無駄が大きい。rem5の重みはQ4_K系（約0.5バイト/パラメータ）で、int8化するとデコードの重み読み出しが約2倍になり不利。通常作業約40 tok/sの律速側には効かない。

## 結論
現行rem5経路を上回る見込みはプリフィルの一桁%のみで、外部依存（Zig＋sdk自作）を既定経路に入れる価値はない。掘るなら自前カーネルでプリフィルだけint8化する形が上限で、優先度は低い。
