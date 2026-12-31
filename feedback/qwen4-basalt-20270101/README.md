# Basalt `qwen4exp` x SoloKV adapter feedback

Date: 2027-01-01

Working adapter patch, reproduction scripts, correctness/performance data and notes for integrating **SoloKV v0.2.0** into **Basalt `qwen4exp`** for **Qwen4-35B-A3B Pi-Agent-v5 NVFP4** on a single RTX 5080 (16 GB, Windows).

## Package

- Zip (472,873 bytes, 99 files, SHA-256 `D6E761D9C621A1919A150CFBEB97DB82D6F8C14D84EC5758B8839712B898EA93`): https://aka.doubaocdn.com/s/DFUxVwlWYP
- Full README, Chinese workflow/pitfall notes, formal and exploratory JSONs, logs, `basalt-qwen4-solokv.patch` (25 tracked files + new `solokv.hpp` / `solokv.cu`), `basalt-model-conversion-companion.patch` (separate, not SoloKV), reproduction scripts/configs, `versions.json` and `MANIFEST.txt` are inside the zip.

## Key results (same-machine, same-round A/B)

- Five-stage regression on patched binary `EB10EB5DBD0F5B7E`: short, spec8, longctx, windowed, recall512k all PASS.
- Standard 512K config, spec off: short chat/prefill2K/19K read+gen are close to baseline (e.g. 19K read 1,120 vs 939 ms).
- After 19K: host/shared memory WS 27.925 -> 17.888 GiB, Private 23.533 -> 15.133 GiB, Shared 24.962 -> 16.614 GiB; GPU dedicated is flat/slightly higher (11.091 -> 11.233 GiB).
- Real 509,306-token injection (two rounds): prefill read baseline 30.66/31.07 s vs SoloKV 75.79/66.07 s (avg 2.30x slower); decode 113.9/130.6 vs 70.7/96.6 tok/s (avg 122.3 vs 83.7 tok/s, -32%). After 512K round 1: dedicated +126 MiB, WS -10.59 GiB, Private -8.39 GiB, Shared -8.30 GiB, free RAM +10.37 GiB.
- Both engines completed the 509K injection without errors; SoloKV answered `M4027` in both rounds, baseline round 1 hit the 24-token cap and round 2 did not answer it (single prompt/two rounds only, not a general recall claim).
- Adapter is opt-in (`BASALT_SOLOKV_CACHE`); spec is opt-in (`BASALT_SOLOKV_SPEC=1`). Only one active conversation is supported; no paged slots, multi-session prefix cache, or concurrency.

## Questions for upstream

1. Is 2.30x slower 512K prefill expected with the 16K chunk cap, and is there a recommended long-context prefill optimization to port?
2. Is the -32% decode tok/s at 512K expected for B=1, or should batched/paged multi-session be prioritized?
3. On a 16 GB card, is porting paged slots / prefix cache to Basalt worth it, or is single-session the intended local mode?
4. Official FP8 projection used without refit for the fine-tuned model: is refit/calibration recommended?
