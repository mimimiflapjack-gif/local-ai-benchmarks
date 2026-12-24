# Windows Glimmer Was 2–10 tok/s. Pyroclast Does 40.1 at 256K

**Conclusion: One RX 7900 XTX, Pyroclast, Muse Glimmer 1.5 30B official INT4, 256K context, 40.1 tok/s. VRAM about 19.5GB. On Windows, DDR4-2666.**

Nano on Pyroclast was 95B, 256K, 110.1 tok/s. Glimmer is the other candidate: image/video/screen capability — the eyes Nano does not have in my setup. It fits in the 24GB VRAM and uses little RAM, so it stays resident for daily use. Nano is for long documents and automation. They do not run at the same time. Video/GUI is not yet reproduced locally (mmproj not installed).

## Numbers (my measurement, 2026-12-23/24)

I measured the sweep from 32K up, not just short context. Japanese long document, prompt about 80% of context, all correct:

llama.cpp ROCm:

| ctx | PP (tok/s) | TG (tok/s) |
| --- | ---: | ---: |
| 32K | 934 | 52.6 |
| 64K | 872 | 49.5 |
| 128K | 768 | 49.8 |
| 256K | 615 | 41.1 |
| 512K | collapsed (VRAM spill) | collapsed (VRAM spill) |

Pyroclast at 256K: **40.1 tok/s**, prompt about 595 tok/s, VRAM about 19.5GB. llama.cpp ROCm at 256K: 41.1 tok/s, prompt about 615, about 3GB more VRAM. Essentially tied; Pyroclast uses less VRAM.

Short context (ctx 8192, llama.cpp): 12/12 correct, median 93.5 tok/s, max 139.5.

Japanese test (JMMLU, 56 questions, temperature 0): Glimmer low 45/56, xhigh 44/56. Nano low 46, max 47 — within noise.

## Why Pyroclast

Other Windows reports on the same card put Glimmer at 2–10 tok/s (llama.cpp Vulkan 2.31, Ollama ROCm 7–10; not my measurement, different routes and conditions). Mine is Windows too: 40.1 at 256K.

For Nano, Pyroclast is in a different league: 110.1 tok/s at 256K. Other people's RX 9070 XT reports: llama.cpp about 32–34, Strata about 51–56, Pyroclast 80.7 tok/s.

Short-context generation is where the big numbers appear: developer-reported Pyroclast Glimmer 170.7 tok/s in a short-context test (not my measurement). At 256K Japanese long document, 40.1 is the number.

Pyroclast: 16-bit KV/weights, 32-bit accumulation, guessing verified by the main model, native MXFP4 for Nano.

## Conditions

CPU Intel Core i7-13700F / RX 7900 XTX 24GB single card / RAM 128GB DDR4-2666 dual-channel (~42.7GB/s theoretical) / Windows 11 / Pyroclast v0.5.2, official INT4-Q4_K. llama.cpp: DFlash2 draft n-max 7, KV q8_0/q8_0, ctx 262144.

Nano: https://zenn.dev/mimimi_flapjack/articles/998300537d7aa0
Data: https://github.com/mimimiflapjack-gif/local-ai-benchmarks
