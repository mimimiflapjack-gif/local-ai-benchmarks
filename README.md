# Nano 95B at 256K: 110.1 tok/s on one RX 7900 XTX (DDR4-2666)

Measured local-LLM benchmarks on one AMD RX 7900 XTX, Windows 11, DDR4-2666.

## Nano 95B — results

Model: NemoChonk Nano 95B-A7B MXFP4. Engine: Pyroclast v0.5.2.
Japanese long documents, prompt ~80% of context, all correct.

| Context | Prompt processing (PP, tok/s) | Generation (TG, tok/s) |
| --- | ---: | ---: |
| 32K | — | 123.6 |
| 64K | — | 117.7 |
| 128K | — | 106.3 |
| 256K | — | 110.1 |
| 256K (rerun) | 3,876.9 | 106.7 |
| 512K | 3,281.6 | 98.7 |

PP was recorded for the 256K rerun and the 512K run; PP for the other rows was not recorded, so it is left blank rather than estimated. A separate 300K run: PP 3,735.8 tok/s, TG 104.8 tok/s.

Other measurements:

| Test | Result |
| --- | --- |
| Short Japanese | 128-137 tok/s |
| JMMLU (56 questions), low | 46/56 |
| JMMLU (56 questions), max | 47/56 |

## Hardware

| Part | Spec |
| --- | --- |
| GPU | RX 7900 XTX 24GB, single card |
| CPU | Intel Core i7-13700F |
| RAM | 128GB DDR4-2666, dual-channel (~42.7GB/s theoretical) |
| OS | Windows 11 |

## Conditions

| Item | Setting |
| --- | --- |
| Engine | Pyroclast v0.5.2 |
| Model file | NemoChonk Nano 95B-A7B MXFP4 |
| MTP / draft | OFF |
| Guess | 3, on |
| VRAM | max 24.63GB at 512K, including desktop |
| System RAM | page-locked experts ~47GB |

Pyroclast design notes: 16-bit KV/weights, 32-bit accumulation, verified guessing, native MXFP4.

## Reference numbers (not my measurements)

| Source | Setup | tok/s |
| --- | --- | ---: |
| Pyroclast developer | Ryzen 9 9950X3D / 96GB DDR5 (speed not stated) | 196.1 |
| Reported, RX 9070 XT | llama.cpp | ~32-34 |
| Reported, RX 9070 XT | Strata | ~51-56 |
| Reported, RX 9070 XT | Pyroclast | 80.7 |

The developer figure and mine were measured under different conditions, so this is not a simple head-to-head comparison. Memory bandwidth may be a factor in the gap.

## Glimmer 30B

Glimmer INT4 on the same PC: 256K 41.1 tok/s, short 12/12 median 93.5 tok/s, JMMLU low 45/56.
Full data: [glimmer-pyroclast.md](glimmer-pyroclast.md)

---

## 日本語（要約）

RX 7900 XTX 1枚、Pyroclast v0.5.2、NemoChonk Nano 95B-A7B MXFP4。
日本語長文書（プロンプトはコンテキストの約80%、全問正解）：

| コンテキスト | PP (tok/s) | TG (tok/s) |
| --- | ---: | ---: |
| 32K | — | 123.6 |
| 64K | — | 117.7 |
| 128K | — | 106.3 |
| 256K | — | 110.1 |
| 256K（再測定） | 3,876.9 | 106.7 |
| 512K | 3,281.6 | 98.7 |

条件：i7-13700F / RAM 128GB DDR4-2666デュアルチャネル（理論帯域約42.7GB/s）/ Windows 11 / MTP・draft OFF / guess 3有効。VRAM最大24.63GB（512K、デスクトップ込み）、RAM約47GB。短文128〜137 tok/s。JMMLU low 46/56、max 47/56。

開発者はRyzen 9 9950X3D / 96GB DDR5（速度不明）で196.1 tok/sと報告。測定条件が完全に同じとは限らないので単純な性能比較ではない。差にはメモリ帯域が要因の可能性もある。

## Links

- Nano article (Zenn): https://zenn.dev/mimimi_flapjack/articles/998300537d7aa0
- Glimmer article (Zenn): https://zenn.dev/mimimi_flapjack/articles/56a70d6ef05e1e
- Glimmer data: [glimmer-pyroclast.md](glimmer-pyroclast.md)
