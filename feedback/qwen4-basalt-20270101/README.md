# Basalt `qwen4exp` 适配 SoloKV 反馈摘要

日期：2027-01-01

在单张 RTX 5080（16 GB，Windows）上把 SoloKV v0.2.0 集成进 Basalt `qwen4exp`，模型 Qwen4-35B-A3B Pi-Agent-v5 NVFP4；包含适配补丁、复现脚本、正确性/性能数据和中文笔记。

## 反馈包

- Zip（472,873 bytes，99 个文件，SHA-256 `D6E761D9C621A1919A150CFBEB97DB82D6F8C14D84EC5758B8839712B898EA93`）：https://aka.doubaocdn.com/s/DFUxVwlWYP
- 包内含完整 README、中文工作流/踩坑笔记、正式和探索 JSON、日志、`basalt-qwen4-solokv.patch`（25 个跟踪文件 + 新增 `solokv.hpp`/`solokv.cu`）、单独标注的 `basalt-model-conversion-companion.patch`、复现脚本/配置、`versions.json`、`MANIFEST.txt`。

## 关键结果（同轮同机 A/B）

- 适配版二进制 `EB10EB5DBD0F5B7E` 五阶段回归 short、spec8、longctx、windowed、recall512k 全部 PASS。
- 标准 512K 配置、spec 关闭：短对话/prefill 2K/19K 的 read+gen 与基线接近（如 19K read 1,120 vs 939 ms）。
- 19K 后主机/共享内存：WS 27.925 → 17.888 GiB，Private 23.533 → 15.133 GiB，Shared 24.962 → 16.614 GiB；GPU 专用显存基本持平/略高（11.091 → 11.233 GiB）。
- 真实 509,306-token 注入（两轮）：prefill read 基线 30.66/31.07 s vs SoloKV 75.79/66.07 s（均值慢 2.30×）；decode 113.9/130.6 vs 70.7/96.6 tok/s（均值 122.3 vs 83.7 tok/s，-32%）。512K 后第 1 轮 dedicated +126 MiB，WS -10.59 GiB，Private -8.39 GiB，Shared -8.30 GiB，空闲 RAM +10.37 GiB。
- 两边 509K 注入均无报错；SoloKV 两轮答出 `M4027`，基线第 1 轮触到 24-token 上限、第 2 轮未答出（仅单 prompt/两轮，不作通用召回结论）。
- 适配器通过 `BASALT_SOLOKV_CACHE` opt-in，spec 通过 `BASALT_SOLOKV_SPEC=1` opt-in；只支持单会话，无分页槽/多会话前缀缓存/并发。

## 想请教上游

1. 16K chunk cap 下 512K prefill 慢 2.30× 是否预期？有推荐的长上下文 prefill 优化可移植吗？
2. 512K 下 decode -32% 是 B=1 预期开销，还是应优先做 batched/paged 多会话？
3. 16 GB 卡上把分页槽/前缀缓存移植到 Basalt 值得吗，还是单会话就是预期本地模式？
4. 官方 FP8 投影未对微调模型重拟合，是否建议做 refit/校准？
