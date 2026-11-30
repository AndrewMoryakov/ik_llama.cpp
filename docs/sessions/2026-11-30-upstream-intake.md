# Upstream intake through 63e7c70ee79c

Assessed 2026-11-30 against the fork as a deliberately divergent product.

## Baseline

- Last incorporated/assessed baseline: `16214732274e07ae9e7c1cda30d52c5b7f5f8718`.
- Assessment-only since it: 10 commits through `ff9b96b0e7c9`, 4 through `c9643aeba313`, and 18 in this cycle (32 assessment-only total).
- Current upstream main: `63e7c70ee79c2c2e2e08715a5db5f8e519c4a258`; compare `c9643aeba313...main`: **18 ahead, 0 behind**.
- Existing intake branch `intake/upstream-2026-11-06`, PR #13 open/draft/base dev. No duplicate branch or PR.
- dev and main both `9aea4daefc7f0043255d78f8cb47ea58179090f8` at inspection. AGENTS blob `51c0405d0c8e0826cb8b16293adcea10344ec684`; FORK_WORKFLOW blob `d0f7b8503bd1200693c672cf7f99bbf0bfbfb623` (same on dev/main).

## Per-SHA decisions (18 commits)

**1 class-1, 15 class-2, 2 class-3.** Assessment only; code ports/tests blocked by no local checkout and DNS failure for github.com.

| SHA/change | Class | Intent, fork adaptation, focused validation |
|---|---:|---|
| [63e7c70](https://github.com/ikawrakow/ik_llama.cpp/commit/63e7c70ee79c2c2e2e08715a5db5f8e519c4a258) CUDA FA stage Q8_0/Q4_0 KV for 2–8-row MMA; cap quantize-MMQ grid Y | 2 | Adapt staging lifetime, in-place buffers and grid limits to fork CUDA FA. Test q=2..8, Q8_0/Q4_0 K/V, masks, tails, grid coverage and GPU parity. |
| [d79124f](https://github.com/ikawrakow/ik_llama.cpp/commit/d79124f516dc570791f5be315f3c45ef7919a68d) MXFP4_R8 CUDA RTR | 2 | Fork has type/layout; adapt RTR repack/split-buffer alignment and tail handling. Test 8-row groups, widths not divisible by 256, dequant/GEMM parity. |
| [2491afe](https://github.com/ikawrakow/ik_llama.cpp/commit/2491afed0e6619ee23bdf6f55816512ab87d82a7) Q3_K_R4 CUDA RTR | 2 | Fork has type; port CUDA traits/dequant/templates only after confirming R4 packing. Test grouped rows, tails, scales, reference GEMM. |
| [bbdab7f](https://github.com/ikawrakow/ik_llama.cpp/commit/bbdab7fe909dab2b4a508e228a11e649daf058ea) NEON MXFP4_R8/Q2_0_R8 GEMM | 2 | Adapt R8 tails, NEON dispatch and Q8_K zero-block sums. Cross-compile/run ARM parity, row/block tails and scalar fallback. |
| [04cadf1](https://github.com/ikawrakow/ik_llama.cpp/commit/04cadf1200cbac4ad6a3b19f3984ac83ea05d057) DFlash/DSpark target-window reuse | 2 | Use contiguous ring view; wrapped window materializes. Preserve append lifetime, version and DSpark geometry. Test wrap/no-wrap, replace/append, rebuild and feature parity. |
| [bd88eaf](https://github.com/ikawrakow/ik_llama.cpp/commit/bd88eafe4ecb6bcafaad29d6e6c2b5f2e98c751a) SITU on MoE-cache CPU misses | 2 | Adapt SITU fused/unfused activation to custom cache, CPU/GPU offload and LoRA eligibility. Test cache hits/misses, CPU-only/mixed offload, LoRA and activation parity. |
| [313297c](https://github.com/ikawrakow/ik_llama.cpp/commit/313297c51492c9357b5cbadab1f9e8522632a290) CUDA concatenations | 2 | Preserve fork shape/stride guards and generic fallback. Test dimensions 0–3, contiguous/non-contiguous, strides and graph capture. |
| [cf1d733](https://github.com/ikawrakow/ik_llama.cpp/commit/cf1d7333b442c35c2c471e0fcd0fac7d9cabedc5) whitespace-only recurrent checkpoint divergence | 2 | Recurrent/hybrid prefix matching tolerates spaces/newlines/tabs; dense remains exact. Test checkpoint/spill restore, whitespace, divergence, dense invalidation and position accounting. |
| [a0f285f](https://github.com/ikawrakow/ik_llama.cpp/commit/a0f285fb92b62591ec0f7d00c4db0e0153478cae) unanchored JSON-schema regex search rules | 2 | Adapt parser/GBNF; reject or warn on unsupported/internal anchors, escapes, lookaround. Test anchored/unanchored, alternatives, groups/classes, escapes and diagnostics. |
| [87d6c79](https://github.com/ikawrakow/ik_llama.cpp/commit/87d6c791c1628c43be52121c75db2685a7d4babe) Gemma4 non-causal vision with compacted SWA | 2 | Adapt bidirectional image span within fork's compacted window view; preserve cache cells/sinks/offsets. Test image compaction, causal text, masks and boundary cases. |
| [ec3e2ad](https://github.com/ikawrakow/ik_llama.cpp/commit/ec3e2ad689fa30080891f2f546d20cef0240790e) GCC16 AArch64 warnings | 1 | Compile-only NEON half-load fix, no semantic change. Port unchanged if expressions remain; GCC16 AArch64 compile and quant kernel tests. |
| [81c6162](https://github.com/ikawrakow/ik_llama.cpp/commit/81c6162927ee18b1ae51044270ce5a2c94d1c90b) MoE lookup geometry for small batches | 2 | Adapt selected-per-token metadata to fork GET_ROWS/custom cache; avoid batch-1 flatten ambiguity. Test 1/2+ tokens, varying expert counts, cache bounds and fallback. |
| [9c2b90b](https://github.com/ikawrakow/ik_llama.cpp/commit/9c2b90b78b939cb8e871da3e3fc88c44b8514020) Inkling2 mix op | 3 | Not applicable: fork has no Inkling2 architecture/graph or GGML op. Reassess only if Inkling2 becomes a fork goal. |
| [bdca259](https://github.com/ikawrakow/ik_llama.cpp/commit/bdca259b93559a3c77eb977fd39a518071c65447) faster AVX2 speculative top-1 | 2 | Fork has 8-wide AVX2 path; adapt 16-wide scan preserving tie/fallback/probability semantics. Test vocab edges/tails, ties, NaNs policy, AVX2 fallback and probability parity. |
| [c67ef3a](https://github.com/ikawrakow/ik_llama.cpp/commit/c67ef3a249659ba1e64c25407a784f95b5251b30) sampling params read after prepare | 2 | Fix ELB temperature transition timing; combine with previously assessed request parse-before-sampler issue. Test temperature start/end, greedy↔sampling, mirostat/adaptive, defaults/reuse/malformed input. |
| [da9549d](https://github.com/ikawrakow/ik_llama.cpp/commit/da9549d78b9522768cb0e34c8c47a915f1f9da44) Inkling2 relative bias inside FA | 3 | Not applicable for same architecture/API absence; do not add generic FA API solely for unsupported Inkling2. |
| [4a8e03c](https://github.com/ikawrakow/ik_llama.cpp/commit/4a8e03c6beb953c57804ffa90d9957d9b2c74eb0) MoE cache entries shared across looped layer visits | 2 | Adapt owner/visit identity and cache clock tick to custom group/LRU and device-share policy. Test repeated visits, owner clock, hits/evictions/stats and budget boundaries. |
| [7b31151](https://github.com/ikawrakow/ik_llama.cpp/commit/7b31151e5a6a36750cee9d64cd5cb322c7a82286) BailingMoE3 M-RoPE pairing | 2 | Fork has BailingMoE3 M-RoPE but no Q/K de-interleave. Correctness port. Test adjacent-pair rotary parity, Q/K/cache, VL prompt and unchanged text-only path. |

## Fork source evidence

- `src/graphs/build_bailingmoe3.cpp` blob `f1caf0e442e8365226fbc2c3eedb50720e34dba7` and `src/graphs/build_deepseek2.cpp` blob `deeab9783964c5a89c383e49464228c03c1e6836`: BailingMoE3 M-RoPE path lacks de-interleave.
- `ggml/include/ggml.h` blob `d3d1af4548dbe89f82c8aeaa59ffa08e05144f3c`: Q3_K_R4, MXFP4_R8 and Q2_0_R8 exist; Inkling2 op absent. `ggml/src/ggml-common.h` blob `07f0bf1d8577e742b7bcb489cdce61600b31a990` has R8 block layouts.
- `src/llama-moe-cache.cpp` blob `d91f666537a87da2f53062bc10b8ab3cb095cf17` and `src/llama-moe-cache-share.h` blob `976535951bcdfaf003af4937ed8de7b2ea4ad487`: custom cache slot maps, LRU groups and device shares.
- `common/speculative-dflash-impl.h` blob `f62a194dc1b5fe5873935aafe8f8ef8d7b434099`: target ring exists; rebuild currently materializes.
- `examples/server/server-context.cpp` blob `c2f1a05d123d9842fa9b6619ac4c0060586f1b07`: ELB parsed after sampler creation; recurrent checkpoint restore uses exact prefix.
- `common/sampling.cpp` blob `af699ef93c34c6965e88cfbf30c69c187f2fa380`: parameters read before prepare; AVX2 speculative top-1 is 8-wide.
- `src/llama-build-context.cpp` blob `fbb9aa17ca15b2880e34725f1f23763388e6b134`: custom MoE GET_ROWS and SITU/fused eligibility.
- `common/json-schema-to-grammar.cpp` blob `e2c4d6ce22e536e3c69115fae40ad14fe5516c22`: custom regex/GBNF converter.
- `ggml/src/ggml-cuda/concat.cu` blob `c8695f2c587ae405dd4014565f02ef3b743e0dc7`, `fattn-new-mma.cu` blob `60cf5fa3b9ced992770d6701a6ecc24c16b68e8d`, `iqk_flash_attn.cpp` blob `21d4032453893b72040a4b0a0f754f23c5cde9bd`, `iqk_gemm_legacy_quants.cpp` blob `ca95af4a8f927578a460cfa9210670080165aa22`: custom CUDA/IQK kernels, require fork-native ports.

## Verification status

CPU Release/CTest, CUDA compile/runtime, ARM/GCC16, model-specific Gemma4/BailingMoE3-VL/DFlash/DSpark, sampling/ELB, JSON-schema, checkpoint and MoE-cache tests: **not run**. No Actions workflows used or created.

Fresh local environment check: current directory `/`, no checkout/remotes; Git status says not a repository. `git ls-remote` fails with `Could not resolve host: github.com`. Connector source inspection was possible, but code ports/build/tests are blocked. No speculative code changes.

## Port priority

1. Sampling/ELB ordering, recurrent checkpoint whitespace, BailingMoE3-VL M-RoPE correctness.
2. MoE-cache small-batch geometry, SITU CPU misses, loop-visit clock accounting.
3. JSON-schema unanchored patterns and Gemma4 compacted SWA.
4. DFlash ring-view and CUDA concat/FA optimizations.
5. R4/R8 CUDA and NEON kernels after local toolchains and numerical gates are available.

Review Complexity: High. Assessment prepared with AI assistance.
