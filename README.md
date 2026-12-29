# Oliver Yu

At work I build enterprise AI platforms: a unified AI gateway, on-premises model serving and a
coding agent. I also measure LLM inference on Apple silicon, AMD Instinct and NVIDIA GPUs: how
well the cache gets reused, what happens under concurrency, whether the same request gives the
same output, where the latency actually goes. When I find a bug in something I depend on, I send
the fix upstream, including to vLLM, MLX, oMLX, ROCm AITER and Apple's coremltools.

[meowcoder.com](https://meowcoder.com) · [Research notes](https://meowcoder.com/en/study/) ·
[tc3oliver@gmail.com](mailto:tc3oliver@gmail.com)

## Upstream contributions

<!-- OSS-SELECTED:START -->
**Apple coremltools**

- Open · [#2876](https://github.com/apple/coremltools/pull/2876 "Release the GIL during native MLModel prediction"): `MLModel.predict()` held the GIL for the whole native Core ML call, so other Python threads in the process stalled behind it. The patch releases it around the native call, with a threading test.

**MLX**

- **Merged** · [#4615](https://github.com/ml-explore/mlx/pull/4615 "Fix lost rank output in the distributed launcher"): The distributed launcher could lose a rank's final output when the process exited before its pipes were drained. The fix reads both pipes to EOF without blocking.

**oMLX**

- **Merged** · [#3685](https://github.com/jundot/omlx/pull/3685 "fix(attention): keep SDPA256 prefill on the bounded route"): The SDPA256 prefill path was picked by how much memory happened to be free, so the same request could give different temperature-0 output in two processes. Now the choice depends only on the input shape.
- **Merged** · [#3840](https://github.com/jundot/omlx/pull/3840 "fix(specprefill): derive draft cache position from attention layers") + [#3842](https://github.com/jundot/omlx/pull/3842 "feat(specprefill): preserve draft recurrent state at cache boundaries"): On hybrid attention/recurrent models the SpecPrefill draft cache never hit: a restored cache looked empty, and recurrent state wasn't saved at block boundaries.
- **Merged** · [#3664](https://github.com/jundot/omlx/pull/3664 "fix(responses): route namespace tool groups through to the model and back"): The Responses API dropped `namespace` tool groups, which is how Codex passes MCP tools, so the model never saw them.
- **Merged** · [#4035](https://github.com/jundot/omlx/pull/4035 "fix(scheduler): clear SpecPrefill state after failures and cache rejects"): After a failed SpecPrefill request, stale state could hang the engine or make the retry prefill the wrong tokens.

**ROCm AITER**

- **Merged** · [#6693](https://github.com/ROCm/aiter/pull/6693 "[Config] Qwen3.8-Flash-Next FP8 fused-MoE tuned configs for gfx942 (MI325X, 304 CUs)"): Qwen3.8-Flash-Next FP8 fused MoE had no tuned rows for MI325X (gfx942, 304 CUs) and ran the default configs. The patch adds eight tuned rows: 3.7–13% less fused-MoE time on those shapes in the tuner's compare report. End to end, cold prefill moved +0.8%; decode mostly doesn't hit the new rows.

**vLLM**

- **Merged** · [#62589](https://github.com/vllm-project/vllm/pull/62589 "[ROCm][Perf][Qwen4Exp] Tile QSA indexer scoring and skip invisible columns"): The ROCm sparse-attention indexer scored every row against the full page-table width; in a 32K prefill on MI325X that kernel took 43% of GPU time. The patch skips columns past each request's visible range and tiles the scoring. AMD's Mikko Tukiainen measured 1.62× geometric-mean output throughput over 12 serving cases on MI355X, and 1.43× on MI325X.
<!-- OSS-SELECTED:END -->

<sub>Status syncs from GitHub daily. The rest:
[All upstream pull requests](#all-upstream-pull-requests).</sub>

## Projects

**[qwen3.8-flash-next-mi325x](https://github.com/tc3oliver/qwen3.8-flash-next-mi325x)**: a vLLM
overlay and serving setup for Qwen3.8-Flash-Next on AMD MI325X. On two GPUs it took 8 × 32K
prefill from 12,966 to 25,917 tok/s against stock vLLM, with GSM8K unchanged; most of that is
the indexer change in vLLM #62589. The overlay also carries an earlier revision of #62590's
sparse-GQA launch profile, and the repo ships tuned AITER MoE tables.
[Case study](https://meowcoder.com/en/work/rocm-kernel-optimization/) ·
[Raw results](https://github.com/tc3oliver/qwen3.8-flash-next-mi325x/tree/main/results)

**[laya-apple](https://github.com/tc3oliver/laya-apple)**: runs
[Laya](https://github.com/NandhaKishorM/laya) on the MLX GPU and the Neural Engine
concurrently, with every output checked against upstream Laya. Profiling showed GPU tail latency climbing
whenever the Neural Engine ran; tracing it led to the coremltools patch above. laya-apple
uses Core ML's async API instead of waiting for the patch, and falls back to its earlier path if
it detects the slow state. Median GPU result return on an M4 Max went from 4–9 ms to about
0.04 ms, with no mismatches across 154 validation runs.
[Research notes](https://github.com/tc3oliver/laya-apple/blob/main/research/README.md) ·
[PyPI](https://pypi.org/project/laya-apple/)

**[llm-inference-systems](https://github.com/tc3oliver/llm-inference-systems)**: experiments on
what inference optimizations cost later requests, and on what actually limits decode. For
Qwen4-35B-A3B on Apple silicon, holding the hyper-connection projections (0.6% of the weights)
at 8-bit kept them on oMLX's fused kernels and made a 3.5-bit build decode 16.1–18.9% faster
(MTP off); a fused routed-decode path made the Hadamard-rotated 4-bit build 8.8–10.9% faster
(MTP off). Upstream PRs: oMLX #6000 and #5998.
Qwen4 replaced a dense 27B as my local production model: on cold-cache 1K–64K prompts it reaches
the first token about 6–7× sooner than the 27B with exact prefill. Against same-size quantization,
only a 2-bit N-gram table won on KL among the compression methods I tried. On gfx942 (MI300X), most
of Qwen4's c=1 speedup came from two recipe settings, AITER and MTP 3; my kernel changes added
1–3% each.
[Case study](https://meowcoder.com/en/work/llm-inference-systems/) ·
[Qwen4 notes](https://github.com/tc3oliver/llm-inference-systems/tree/main/research-threads/qwen4-mac) ·
[Qwen4 article (Chinese)](https://meowcoder.com/study/261209-qwen4-mac-mi300x/) ·
[Engineering notes](https://github.com/tc3oliver/llm-inference-systems/blob/main/ENGINEERING.md)

**[Embed2ASR](https://github.com/tc3oliver/embed2asr)**: a small reader trained on a frozen
EmbeddingGemma 2 audio encoder transcribes Mandarin, English and code-switched speech. On one MI300X it ran 4.16× faster than Whisper large-v3,
which wins on most test sets. [TingMix](https://github.com/tc3oliver/tingmix) is the follow-up, with
LoRA on the encoder, a larger reader and streaming.
[Case study](https://meowcoder.com/en/work/embed2asr/) ·
[Write-up](https://meowcoder.com/study/261016-embed2asr-frozen-encoder/)

**[PiShip](https://github.com/tc3oliver/piship)**: lets a company ship
[Pi](https://github.com/earendil-works/pi) as its own coding agent without forking it. Pi keeps
the agent loop and tools; PiShip adds OIDC login, short-lived credentials for an internal LLM
gateway, policy, MCP rules and a sandbox. If a required sandbox can't start, the command doesn't
run. Pre-release; every release archive is attested and built twice to check that the
payloads match. Written in TypeScript.
[Status](https://github.com/tc3oliver/piship/blob/main/docs/status.md) ·
[Enterprise integration](https://github.com/tc3oliver/piship/blob/main/docs/enterprise-integration.md)

Smaller things: [SignalForge](https://github.com/tc3oliver/signalforge), a self-hosted
intelligence pipeline; [version-aware-code-mcp](https://github.com/tc3oliver/version-aware-code-mcp),
an MCP server that keeps a coding agent's code search on the right commit;
[qwen3.8-27b-5070ti-eval](https://github.com/tc3oliver/qwen3.8-27b-5070ti-eval), a pre-registered
evaluation of a 27B model on one 16 GB RTX 5070 Ti (92.1 % on HumanEval+);
[claude-team-kit](https://github.com/tc3oliver/claude-team-kit), a Claude Code plugin that limits
concurrent agent-team workers and shows them in a Mission Control pane
(pre-release); [Shouri](https://shouri.app);
[my coding-agent skills](https://github.com/tc3oliver/skills).

## Writing

I write up research [on my site](https://meowcoder.com/en/study/), in Traditional
Chinese. Two good places to start:
[當 prefill 變快，agent 反而變慢](https://meowcoder.com/study/260920-inference-reusable-state/)
and [償還 reusable state 的債](https://meowcoder.com/study/260921-canonical-state-debt-recovery/).

## All upstream pull requests

<!-- OSS-AUTO:START -->
67 pull requests to projects I don't maintain: 45 merged · 22 open.

**Apple coremltools** (1 open)

- ○ [#2876](https://github.com/apple/coremltools/pull/2876) Release the GIL during native MLModel prediction

**MLX** (1 merged)

- ✓ [#4615](https://github.com/ml-explore/mlx/pull/4615) Fix lost rank output in the distributed launcher

**oMLX** (10 merged · 3 open)

- ✓ [#6000](https://github.com/jundot/omlx/pull/6000) fix(oq): pin Qwen4 hyper-connection projections to a fused-kernel width
- ✓ [#5930](https://github.com/jundot/omlx/pull/5930) fix(oq): pass trust\_remote\_code to the streamed oQe refine tokenizer load
- ✓ [#6013](https://github.com/jundot/omlx/pull/6013) fix(admin): reject model load while unload is pending
- ✓ [#4822](https://github.com/jundot/omlx/pull/4822) fix(unlimited-ocr): don't add a second &lt;image&gt; to a prompt that has one
- ✓ [#4035](https://github.com/jundot/omlx/pull/4035) fix(scheduler): clear SpecPrefill state after failures and cache rejects
- ✓ [#3685](https://github.com/jundot/omlx/pull/3685) fix(attention): keep SDPA256 prefill on the bounded route
- ✓ [#3842](https://github.com/jundot/omlx/pull/3842) feat(specprefill): preserve draft recurrent state at cache boundaries
- ✓ [#3840](https://github.com/jundot/omlx/pull/3840) fix(specprefill): derive draft cache position from attention layers
- ✓ [#3746](https://github.com/jundot/omlx/pull/3746) fix(ane): avoid impossible sequence-length guidance below the ANE minimum
- ✓ [#3664](https://github.com/jundot/omlx/pull/3664) fix(responses): route namespace tool groups through to the model and back
- ○ [#5998](https://github.com/jundot/omlx/pull/5998) perf(qwen35-moe): fused one-token and verify-window experts for grouped oQh
- ○ [#4461](https://github.com/jundot/omlx/pull/4461) fix(specprefill): keep manual\_rope output in the input dtype
- ○ [#3756](https://github.com/jundot/omlx/pull/3756) fix(specprefill): preserve the full static system/tool prefix

**Other projects** (34 merged · 18 open)

- ✓ [vllm-project/vllm#66485](https://github.com/vllm-project/vllm/pull/66485) \[ROCm\]\[Perf\] Use 64 split-KV segments for small decode batches on gfx942
- ✓ [vllm-project/vllm#66484](https://github.com/vllm-project/vllm/pull/66484) \[ROCm\]\[Perf\] Tune MXFP4 MoE tiles on gfx942
- ✓ [vllm-project/vllm#64662](https://github.com/vllm-project/vllm/pull/64662) \[ROCm\]\[Perf\] Add MI325X TP4 FP8 fused MoE config for Qwen3.8-Flash-Next
- ✓ [aethai/ro3emu-server#422](https://github.com/aethai/ro3emu-server/pull/422) Add a Traditional Chinese text language (--lang zh-TW)
- ✓ [vllm-project/vllm#62589](https://github.com/vllm-project/vllm/pull/62589) \[ROCm\]\[Perf\]\[Qwen4Exp\] Tile QSA indexer scoring and skip invisible columns
- ✓ [vllm-project/vllm#62590](https://github.com/vllm-project/vllm/pull/62590) \[ROCm\]\[Perf\]\[Qwen4Exp\] Tune sparse GQA prefill profile on gfx942 and gfx950
- ✓ [elie222/rakazo#3933](https://github.com/elie222/rakazo/pull/3933) fix(installer): read the tag the way Compose does
- ✓ [elie222/rakazo#3932](https://github.com/elie222/rakazo/pull/3932) fix(installer): download Compose files from the pinned release
- ✓ [BerriAI/litellm#47484](https://github.com/BerriAI/litellm/pull/47484) fix(least-busy): reserve the picked deployment so a burst of requests spreads out
- ✓ [0c-biggo/0c-ime#51](https://github.com/0c-biggo/0c-ime/pull/51) perf: 按鍵熱路徑的段級重排快取與更正索引，行為不變
- ✓ [aethai/ro3emu-server#371](https://github.com/aethai/ro3emu-server/pull/371) Download a package over several connections
- ✓ [ROCm/aiter#6692](https://github.com/ROCm/aiter/pull/6692) \[CK\] \[Bugfix\] FMoE tuner: use all sources for shapes FlyDSL v2 cannot tune
- ✓ [wangzan101/Mika#14](https://github.com/wangzan101/Mika/pull/14) Anthropic 请求在最后一条 user 消息上标缓存
- ✓ [elie222/rakazo#2119](https://github.com/elie222/rakazo/pull/2119) fix(approvals): refuse a retry of an action the user denied in the same run
- ✓ [elie222/rakazo#2231](https://github.com/elie222/rakazo/pull/2231) docs(self-host): restricted egress on Docker-in-VM hosts (OrbStack)
- ✓ [elie222/rakazo#2230](https://github.com/elie222/rakazo/pull/2230) fix(web): let web\_fetch read past a truncated page
- ✓ [elie222/rakazo#2234](https://github.com/elie222/rakazo/pull/2234) fix(bot-messages): don't relay a bare NO\_RESPONSE to the asking bot
- ✓ [recursive-oss/rec#27](https://github.com/recursive-oss/rec/pull/27) Raise the HTTP server's listen backlog to 32
- ✓ [elie222/rakazo#2232](https://github.com/elie222/rakazo/pull/2232) fix(routines): refuse duplicate and excess routines in schedule\_create
- ✓ [elie222/rakazo#2101](https://github.com/elie222/rakazo/pull/2101) fix(mcp): honour the private-endpoint opt-in during OAuth
- ✓ [elie222/rakazo#2190](https://github.com/elie222/rakazo/pull/2190) fix(runtime): skip the SDK retry when a backup model is set
- ✓ [elie222/rakazo#2181](https://github.com/elie222/rakazo/pull/2181) fix(runs): deny an expired run's open approval
- ✓ [elie222/rakazo#2171](https://github.com/elie222/rakazo/pull/2171) fix(runs): deny an open approval when its run is stopped
- ✓ [elie222/rakazo#2167](https://github.com/elie222/rakazo/pull/2167) docs(self-host): restore a production snapshot into a new stack
- ✓ [elie222/rakazo#2168](https://github.com/elie222/rakazo/pull/2168) test(adapters): cover backup-model switching and the sub-agent tool-call fuse
- ✓ [elie222/rakazo#2149](https://github.com/elie222/rakazo/pull/2149) fix(approvals): replace the opposite rule when one is set
- ✓ [elie222/rakazo#2102](https://github.com/elie222/rakazo/pull/2102) fix(computer): resolve a leading \~ in file tool paths to the computer's home
- ✓ [elie222/rakazo#2103](https://github.com/elie222/rakazo/pull/2103) fix(routines): don't charge tool discovery against a watched tool's timeout
- ✓ [api7/aisix#1348](https://github.com/api7/aisix/pull/1348) refactor(bedrock): send Converse request bodies with a stable key order
- ✓ [ROCm/aiter#6693](https://github.com/ROCm/aiter/pull/6693) \[Config\] Qwen3.8-Flash-Next FP8 fused-MoE tuned configs for gfx942 (MI325X, 304 CUs)
- ✓ [NandhaKishorM/laya#260](https://github.com/NandhaKishorM/laya/pull/260) docs: add laya-apple to Community Tools
- ✓ [eiei114/pi-model-fallback#64](https://github.com/eiei114/pi-model-fallback/pull/64) fix(error-status): parse "Error: &lt;status&gt;" with no colon after the status
- ✓ [DrJuChunKoO/TransPal-gemini-transcriber#1](https://github.com/DrJuChunKoO/TransPal-gemini-transcriber/pull/1) feat: add resume-from-interruption support for long audio transcriptions
- ✓ [Baseflow/screenrecorder#9](https://github.com/Baseflow/screenrecorder/pull/9) fix: fix the black background
- ○ [vllm-project/vllm#78599](https://github.com/vllm-project/vllm/pull/78599) \[ROCm\]\[Perf\]\[DSv4.1\] Faster gfx942 large-step MoE kernels
- ○ [vllm-project/vllm#78336](https://github.com/vllm-project/vllm/pull/78336) \[Bugfix\]\[ROCm\] Route DeepSeek-V4.1 image tokens with bias\_vl in AITER W4A16 MoE
- ○ [sgl-project/sglang-omni#6049](https://github.com/sgl-project/sglang-omni/pull/6049) \[Fix\] Nemotron 3.5 ASR: limit an offline batch by its padded audio length
- ○ [vllm-project/vllm#77345](https://github.com/vllm-project/vllm/pull/77345) \[Bugfix\]\[ROCm\]\[DSv4.1\] Do not build mono decode kernels while serving
- ○ [vllm-project/vllm#75805](https://github.com/vllm-project/vllm/pull/75805) \[Perf\]\[MoE\] Add A100-SXM4-40GB BF16 fused MoE configs for five shapes
- ○ [ROCm/aiter#9419](https://github.com/ROCm/aiter/pull/9419) \[FlyDSL\] \[QSA\] Add a 304-CU MI300X entry to the sparse prefill calibration (draft)
- ○ [ROCm/aiter#9384](https://github.com/ROCm/aiter/pull/9384) \[FlyDSL\] QSA sparse prefill: head-major packed K/V for HK&gt;1 on gfx942 (draft)
- ○ [ROCm/aiter#9383](https://github.com/ROCm/aiter/pull/9383) perf(moe): skip gfx942 block-scale stage-1 split-K above one padded token
- ○ [vllm-project/vllm#72457](https://github.com/vllm-project/vllm/pull/72457) \[ROCm\]\[Doc\] Verify Qwen4-35B-A3B FP8 recipe on MI300X and MI325X
- ○ [vllm-project/vllm#72424](https://github.com/vllm-project/vllm/pull/72424) \[ROCm\]\[Benchmark\] Skip num\_warps=1 large-tile configs in MoE tuning (draft)
- ○ [vllm-project/vllm#63746](https://github.com/vllm-project/vllm/pull/63746) \[Perf\]\[Attention\] Larger prefill Q tile for Triton unified attention on sm80/sm89
- ○ [Neywa-Labs/mlx-vlm#2596](https://github.com/Neywa-Labs/mlx-vlm/pull/2596) Compile Flint expert routing
- ○ [ml-explore/mlx-lm#2006](https://github.com/ml-explore/mlx-lm/pull/2006) Skip fully masked key tiles in Flint sliding-window prefill
- ○ [recursive-oss/rec#25](https://github.com/recursive-oss/rec/pull/25) Use the causal mask mode for global-layer prefill attention
- ○ [recursive-oss/rec#22](https://github.com/recursive-oss/rec/pull/22) Resolve each KV address once per token in long-context attention
- ○ [recursive-oss/rec#21](https://github.com/recursive-oss/rec/pull/21) Skip fully masked key tiles in sliding-window prefill attention
- ○ [BerriAI/litellm#47483](https://github.com/BerriAI/litellm/pull/47483) fix(http\_handler): keep the connect timeout bounded when a request passes a numeric timeout
- ○ [ray-project/llmperf#100](https://github.com/ray-project/llmperf/pull/100) feat: Support reasoning\_content in OpenAI chat completions streaming response

<details>
<summary>Superseded, not counted</summary>

- [jundot/omlx#3793](https://github.com/jundot/omlx/pull/3793) feat(specprefill): recover reusable prefix state during idle time, replaced by [#3964](https://github.com/jundot/omlx/pull/3964), [#3962](https://github.com/jundot/omlx/pull/3962)

</details>
<!-- OSS-AUTO:END -->
