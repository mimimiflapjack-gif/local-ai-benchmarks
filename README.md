# Pyroclast Is the Strongest Engine for Nano on AMD [Measured]

**Conclusion: One RX 7900 XTX, Pyroclast, NemoChonk Nano 95B-A7B MXFP4, 256K context, 110.1 tok/s.**

I was looking for the strongest local model for my current hardware. Nano and Glimmer were the candidates. Nano was shockingly fast.

Japanese long documents, prompt ~80% of context, all correct: 32K 123.6, 64K 117.7, 128K 106.3, 256K 110.1 (rerun 106.7), 512K 98.7 tok/s. Short Japanese 128-137 tok/s. JMMLU 56 low 46/56 max 47/56.

16-bit KV/weights, 32-bit accumulation, verified guessing, native MXFP4. Reported 9070 XT Nano (not my measurement): llama.cpp ~32-34, Strata ~51-56, Pyroclast 80.7 tok/s.

Conditions: MTP/draft OFF. Guess 3 on. CPU Intel Core i7-13700F / RX 7900 XTX 24GB single card / RAM 128GB DDR4-2666 dual-channel (~42.7GB/s theoretical) / Windows 11 / Pyroclast v0.5.2. VRAM max 24.63GB at 512K incl desktop. RAM page-locked experts ~47GB. Developer (Ryzen 9 9950X3D / 96GB DDR5, speed not stated) reports 196.1 tok/s. Mine is DDR4-2666 dual-channel and still 110.1 at 256K, measured on this PC. Memory bandwidth may be a factor in the gap, but conditions are not identical, so this is not a simple head-to-head comparison.

Glimmer INT4, 256K 41.1 tok/s, short 12/12 median 93.5, JMMLU low 45/56.

---

# PyroclastがAMDでNano最強エンジン【実測】

**結論：RX 7900 XTX 1枚、Pyroclast、NemoChonk Nano 95B-A7B MXFP4、256Kで110.1 tok/s。**

今のハードで一番強いローカルモデルを探したら、NanoとGlimmerが候補に挙がった。その中でNanoがあまりにも速すぎて、超びっくりした。

日本語長文書：32K 123.6、64K 117.7、128K 106.3、256K 110.1、512K 98.7 tok/s。短文128〜137。JMMLU low 46/56 max 47/56。

条件：MTP/draft OFF。guess 3有効。CPU Intel Core i7-13700F。RAM 128GB DDR4-2666デュアルチャネル（理論帯域約42.7GB/s）。VRAM最大24.63GB。RAM約47GB。開発者はRyzen 9 9950X3D / 96GB DDR5（速度不明）で196.1報告。このPCのDDR4-2666デュアルチャネルでも256Kで110.1実測。差にはメモリ帯域が要因の可能性もあるが、測定条件が完全に同じとは限らないので単純な性能比較ではない。

## Links

Nano (Zenn): https://zenn.dev/mimimi_flapjack/articles/998300537d7aa0

Glimmer (Zenn): https://zenn.dev/mimimi_flapjack/articles/56a70d6ef05e1e

Glimmer data: [glimmer-pyroclast.md](glimmer-pyroclast.md)
