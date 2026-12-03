# Upstream intake — 2026-12-03

## Scope and baseline

Repository: `ikawrakow/ik_llama.cpp`, branch `main`.
Fork: `AndrewMoryakov/ik_llama.cpp`.
Last assessed upstream HEAD: `e7742f5281b139cbaf141afb4d4de1ca9820fdd8`.
Current upstream HEAD: `24152da2357bbf849558d698f567f5c8616008e8`.
Compare result: **6 commits ahead, 0 behind**.

The six commits were fetched individually through the GitHub commit API and their patches inspected. They form six logical changes. No merge, cherry-pick, code port, or edit to `dev`/`main` was made.

## Repository instructions and integration state

Read current `AGENTS.md` and `FORK_WORKFLOW.md` on both `dev` and `main`.
- `AGENTS.md` blob: `51c0405d0c8e0826cb8b16293adcea10344ec684` (same on dev/main).
- `FORK_WORKFLOW.md` blob: `d0f7b8503bd1200693c672cf7f99bbf0bfbfb623` (same on dev/main).

The workflow calls the recurring integration lane `upstream-sync` → `dev`; `main` is promoted only by fast-forward after gates. The user-requested intake PR route is already represented by the existing dedicated `intake/upstream-2026-11-06` branch and PR #13 into `dev`; it was reused rather than creating a duplicate. This assessment remains documentation-only and is not merged into dev.

## Commit-by-commit assessment

### 1. `24152da2357bbf849558d698f567f5c8616008e8` — server: empty JSON schema means any object
**Decision: Class 1 — applicable unchanged.**

The server now normalizes an empty object schema to `{"type":"object"}`, except when active tool calls take precedence (`has_tools && tool_choice != "none"`). The fork's `examples/server/server-common.cpp` has the same response_format/json_schema parsing structure and does not currently perform this normalization.

Focused tests:
- empty `json_schema: {}` constrains output to an object;
- `response_format: {type:"json_object"}` with omitted/empty schema;
- tools active with `tool_choice:auto` or required: tool grammar must retain precedence;
- tools absent and `tool_choice:none`;
- explicit non-empty schema and explicit grammar unchanged.

Risk: response-format and tool grammar precedence. This is a small server-only semantic fix; no memory, mmap, MoE cache, or backend interaction expected.

### 2. `48e450c8189837221a9a42af9dc1b1aca1e5ee27` — skip preparation for masked fused MoE matmuls
**Decision: Class 2 — adapt to fork.**

Upstream factors all-inactive expert-ID detection into a helper and applies it to fused up/gate. It also adds an opt-in no-write-empty flag: for CPU fused up/gate, when no eval callback is installed, the downstream CPU down-projection ignores inactive inputs, so writing a zero output can be skipped. The existing MoE prefetch hook remains before the fast path.

The fork has its own fused CPU up/gate and CPU/GPU expert split semantics. Do not copy the optimization blindly:
- preserve prefetch/cache hooks and negative-ID conventions;
- check every token/ID with bounds-safe semantics, not just one row;
- preserve zero-fill whenever any consumer, eval callback, graph observer, or non-CPU path can read the output;
- only permit no-write when the graph proves the consumer ignores those rows;
- retain correct behavior for mixed active/inactive IDs and nontrivial strides.

Focused tests: all-negative IDs, out-of-range IDs, all-inactive CPU, mixed IDs, CPU/GPU split, eval callback on/off, fused activation fallback, output poison-pattern detection, and multithreaded execution.

Risk: uninitialized output becoming observable; prefetch/cache accounting accidentally skipped; custom MoE cache and device-share behavior. No port performed.

### 3. `26cbc59d7b28adb88c321d4e6d4864495b22567d` — CUDA FA in-place Q8_0/Q4_0 KV for speculative verify
**Decision: Class 2 — adapt to fork.**

Adds a specialized CUDA Flash Attention MMA path for Q8_0/Q4_0 KV rows, using in-place staging/conversion for selected dimensions and short query-row regimes, with additional template instances and revised row/tile geometry.

The fork has custom CUDA attention and IQK/MMVQ paths. Port only after checking dispatch precedence and shared-memory layout; do not replace the fork's specialized path globally. Preserve fallback for unsupported dimensions, masks, GQA layouts, devices without cp.async, and non-Q4/Q8 KV types.

Focused tests: D=128/256, query rows around 32, K/V row counts around the 8192 threshold, Q8_0/Q4_0, short and long contexts, masks, GQA, tails, cp.async-capable and fallback architectures. Compare output against the existing CUDA and CPU reference paths.

Risk: shared-memory overlap/alignment, row strides, speculative verification semantics, and regressions in custom KV-cache layouts. Since the path stages KV data, explicitly verify it does not mutate mmap-backed or shared cache storage.

### 4. `4a82951e6e322c73ef0fee49d2e4e1871f7aa912` — I32 DUP support
**Decision: Class 2 — adapt pending fork implementation inspection.**

Adds a dedicated `ggml_compute_forward_dup_i32` for I32 source tensors, supporting I32-to-I32 duplication via the F32 copy implementation and contiguous I32-to-F32 conversion with block-parallel work partitioning.

The change is localized to GGML DUP dispatch, but the fork's `ggml/src/ggml.c` exceeds the ordinary Contents response path and was not treated as empty or as evidence of absence. A verified local source checkout is required before porting to avoid duplicating existing fork handling or violating its tensor stride conventions.

Focused tests: I32→I32 contiguous copy, I32→F32 conversion, element counts below/at/above 256, multiple worker counts, non-contiguous source/destination behavior, and unsupported destination types. Compare every output element to scalar conversion.

Risk: only contiguous I32→F32 is handled by the upstream addition; do not silently broaden or narrow fork stride support without tests. No port performed.

### 5. `2687d764ece35d28394e114fda251fe2888472ed` — create Inkling2 expert views only when needed
**Decision: Class 3 — intentionally not applicable.**

This changes Inkling2 graph construction and per-visit expert weight views. The fork's `src/graphs/build_inkling2.cpp` is absent on current `dev`; this is model-specific graph code, not a generic GGML improvement. Do not introduce Inkling2-only graph and cache machinery as an isolated upstream sync.

### 6. `c1e7edf131951e2cdcf8f49d6c41500da0769153` — Inkling2 convolution op
**Decision: Class 3 — intentionally not applicable.**

Adds a new GGML op, CPU/CUDA kernels, RPC op-count change, and Inkling2 graph dispatch for recurrent convolution. The fork lacks the Inkling2 graph/model implementation, so the op has no supported consumer. Reconsider only as part of a deliberate Inkling2 model-support project with RPC protocol and backend tests.

## Summary

| Class | Logical changes |
|---|---:|
| 1 — applicable unchanged | 1 |
| 2 — adapt to fork | 3 |
| 3 — intentionally not applicable | 2 |
| **Total** | **6** |

## Verification and blockers

- Upstream compare: `e7742f5281b1` → `24152da2357b`: 6 ahead, 0 behind.
- The six canonical commit objects and patches were fetched; the two Inkling2 commits are excluded based on missing fork graph support.
- No local repository checkout is mounted in this execution environment. `/` is not a Git working tree; therefore no clean status, remotes, local branch graph, build, or focused test run can be truthfully reported.
- GitHub Actions were not created, enabled, or used.
- No CPU Release build, CTest, CUDA compile/runtime, server integration test, or model smoke test was run.
- No code ports were made. `dev` and `main` were not modified.
- I32 DUP remains explicitly provisional until the fork's large `ggml/src/ggml.c` is inspected from a verified blob/checkout.
- PR #13 remains draft because relevant builds and focused tests are unavailable.

Next implementation order once a verified checkout is available:
1. Empty-schema normalization (small server-only fix).
2. I32 DUP after inspecting the complete fork GGML blob and existing dispatch.
3. Masked fused MoE fast path with poison-output and callback safety tests.
4. CUDA in-place KV staging after architecture-specific compilation and numerical comparison.
