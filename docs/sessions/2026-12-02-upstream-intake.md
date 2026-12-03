# Upstream intake — 2026-12-02

## Range and state

- Repository: `ikawrakow/ik_llama.cpp`, remote name required by policy: `ik-upstream`.
- Last assessed upstream HEAD: `02bc41b191f2dddbfa8697b507304408956fb6c5`.
- Current upstream `main` HEAD: `e7742f5281b139cbaf141afb4d4de1ca9820fdd8`.
- GitHub compare: 11 commits ahead, 0 behind.
- The 11 commits in this range are listed below. The range includes all commits after the 2026-12-01 assessment.
- Fork `dev` and `main` are identical at `9aea4daefc7f0043255d78f8cb47ea58179090f8`.
- `AGENTS.md` blob: `51c0405d0c8e0826cb8b16293adcea10344ec684`; `FORK_WORKFLOW.md` blob: `d0f7b8503bd1200693c672cf7f99bbf0bfbfb623`. Both hashes match on dev and main. The workflow names `upstream-sync` as the integration lane, then `dev`; do not treat the fork as a mirror or update main directly.
- Existing PR #13 remains open/draft, head `intake/upstream-2026-11-06` at `1b5a0724d141084b40ced5a544144aa77237264a`, base `dev` at `9aea4daefc7f0043255d78f8cb47ea58179090f8`. It already carries the prior assessment-only history; no duplicate PR or branch was created.

## Decisions

### 1. `12149d4908e113f12ef58cc5641224c8a26e8159` — DFlash/DSpark KV cache projection moved into prompt processing
**Class 2 — applicable only with fork adaptation.**

Upstream adds an explicit prefill preparation hook, projects target KV during prompt processing, tracks cache version/up-to-date state, uses packed feature rows to avoid host copies, and clears cached graph pointers through a helper. It also changes server/main/spec-bench scheduling and DFlash KV graph compute status handling.

Fork adaptation required: preserve target-window ring wrap/materialization semantics, request/slot lifecycle, cache graph/scheduler ownership, backend buffer lifetimes, prompt cache reuse, and all fork-specific DFlash counters. The packed-data fast path must not retain a pointer past the source vector lifetime. Removing host copies must be evaluated against the fork's custom memory and mmap/offload behavior; no assumptions about pinned or mapped memory are safe without backend tests.

Focused tests: contiguous and wrapped target windows; prompt with no generated token; cache version unchanged/changed; prompt-cache reuse; short context/batch/predict budgets; failure/abort during graph compute; CPU and CUDA backend; no stale graph/input pointers after resize/free. Run DFlash/DSpark model smoke and spec-bench comparison. Not ported.

### 2. `f02295b0dfae5971fd19294e257f0f7834322842` — IQ3_KS_R16 AVX2 kernel correction
**Class 2 — applicable only after confirming fork-specific Q8 row layout.**

Upstream changes the Q8 operand addressing in `mul_mat_iq3ks_r16_q8_0_x4_avx2` from a packed `block_q8_0_x4` interpretation to per-row `block_q8_0` indexing. This is a correctness fix, not just a speed change. The fork has a heavily customized IQK legacy quant path; preserve its packing and multi-row conventions. Do not transplant until the exact fork kernel and caller's Q8 packing contract are compared.

Focused tests: scalar reference; nrc_y=1..4; multiple K blocks; odd/tail rows; packed and non-packed caller paths; AVX2 parity against scalar and any VNNI implementation. Not ported.

### 3. `a93287772a9b33eba5b97a8c4d583bcd533c9fc4` — server context checkpoint restore and spill eviction
**Class 2 — applicable only with fork adaptation.**

Upstream corrects checkpoint endpoint inclusion (`pos_max + 1`), uses absolute KV positions with shared system prompt offsets, changes recurrent prefix verification, avoids unnecessary SWA rewind except OpenPangu, and spills only resident entries so already-spilled disk checkpoints survive until the total cap.

This is directly relevant to the fork's custom checkpoint-to-disk spill. Adapt against the fork's own checkpoint metadata, spill-path ownership, variance eviction and token-position model. In particular, never evict/delete a spilled file while merely rotating resident entries; ensure invalidation still removes files and absolute/relative position conversions remain consistent for MTMD/M-RoPE and shared system prompts.

Focused tests: shared system prompt; recurrent whitespace-compatible prefix; last checkpoint token included/excluded boundary; SWA restore; OpenPangu rewind; resident vs spilled eviction; total cap; spill-file lifetime and cleanup; M-RoPE/MTMD positions. Not ported.

### 4. `ea0d7e61fafb99434f262ca40d68b110d64a03d0` — NEON IQ1_KT through IQ4_KT quantization
**Class 2 — applicable only with numerical adaptation/validation.**

Adds ARM NEON vectorized KT candidate search and accumulation, with a GCC-specific barrier to prevent contraction/fusion changing score arithmetic. Fork has custom IQK quantization. Preserve its quantization determinism, tie-breaking, cluster indexing and compiler guards.

Focused tests: IQ1_KT/IQ2_KT/IQ3_KT/IQ4_KT output parity against scalar reference; GCC and Clang AArch64; group sizes 4/8; cluster sizes 256/6561 and general path; ties and zero/near-zero blocks; repeatability and quantized model quality. Not ported.

### 5. `e061242ec39f6a8530b4d0b8d9b9bdef31241a99` — ngram/suffix self-speculation with MTMD
**Class 2 — applicable only with fork adaptation.**

Upstream permits text-only ngram/suffix draft stages with multimodal prompts by filtering `LLAMA_TOKEN_NULL` media positions from the history passed to those drafters. Fork server has its own token-history, slot and speculative stage lifecycle. Use per-slot scratch storage or another concurrency-safe lifetime; do not introduce a process-global scratch vector if server request processing can become concurrent/re-entrant. Preserve token/position correspondence for MTP/DFlash stages.

Focused tests: text-only unchanged; image/audio markers filtered; repeated media markers; multiple slots; concurrent requests; suffix/ngram map variants; draft positions and acceptance remain correct. Not ported.

### 6. `7d57c876d7b21ab29d2ede720350e72b0ef187bc` — opt-in Linux O_DIRECT tensor reads
**Class 2 — applicable only with fork adaptation.**

Adds `LLAMA_LOAD_DIRECT=1` and `LLAMA_LOAD_THREADS`, using O_DIRECT for large tensors in standalone host buffers, excluding mmap buffers, via a 64 MiB aligned bounce buffer and buffered fallback. It is explicitly opt-in because it bypasses page cache and harms repeated loads.

This fork's differentiator is memory pressure, mmap, swap behavior and custom MoE placement. Do not enable by default. Audit file abstraction (including multi-file GGUF), file offsets, alignment requirements, short reads/EINTR, EOF at final unaligned file range, allocation failure, tensor validation, concurrent file descriptor use, pinned host buffers, and fallback semantics. Compare page-cache/mmap and cold/warm startup. The upstream implementation's single `pread` handling needs scrutiny for short reads and alignment constraints before any port.

Focused tests: aligned/unaligned offsets and sizes; short read/EINTR; EOF; tmpfs/unsupported O_DIRECT fallback; multi-shard files; mmap exclusion; CUDA-host pinned buffer; check_tensors; cold and warm load; RSS/page-cache and throughput under swap pressure. Not ported.

### 7. `66d064ec567601256bd4065afc9ffe1f21de80b` — MTMD vision Flash Attention / IQK no-mask path
**Class 2 — provisional; upstream commit diff could not be fetched.**

Search result identifies the change: MTMD honors requested Flash Attention rather than forcing it off; IQK FA adds a no-mask helper using a zero mask and compact padded K/V for unaligned lengths, with shape validation before allocation. Masked hot path is intended to remain unchanged. The commit search result returned a 39-character SHA, and the commit endpoint rejected it as not found. The commit URL is known, but exact patch evidence is unavailable; this decision remains provisional and no port is authorized.

Fork adaptation must preserve MTMD's flash-attention selection, IQK backend capability checks, K/V layout, padding/stride and mask semantics. Focused tests: null mask, aligned/unaligned K/V, padding boundaries, invalid shapes before allocation, masked-path regression, CPU/GPU numerical parity, Gemma4 vision smoke. Re-fetch the canonical SHA/diff before implementation.

### 8. `46b81193c59424967bee38993d56e523eb41aefc` — large grammar repetition upper bounds
**Class 1 — applicable unchanged.**

Allows a repetition maximum above `MAX_REPETITION_THRESHOLD` to become unbounded while still rejecting an excessive minimum. The fork's `src/llama-grammar.cpp` has the same threshold and rejects both large minima and maxima. The change addresses JSON Schema maxLength-like bounds that otherwise invalidate the grammar and can remove tool constraints entirely.

Focused tests: `{0,20000}`, `{1,20000}`, `{2001,3000}` rejected due to minimum, exact bounded repetition below threshold, unbounded forms, JSON Schema tool-call grammar. Not ported.

### 9. `06a22279b16b2396414768b2fb4c69b1d77959dd` — compute make_qx_quants candidate levels once
**Class 1 — applicable unchanged, subject to output identity.**

Adds an auxiliary candidate buffer so the winning candidate quant levels are copied rather than recomputed. The fork's `ggml/src/ggml-quants.c` has the same `make_qx_quants` implementation and call sites. It is a quantizer performance change with potential stack/candidate-buffer correctness implications.

Focused tests: byte-identical quantized output for affected Q3_K/Q6_K/Q4_0/Q5_0 and other call sites; imatrix and no-imatrix; all-zero blocks; boundary values; sanitizer/stack checks; quantization throughput. Not ported.

### 10. `18a84aae096bc8465420fc573c5529fe4c0d9f1f` — ICC errors/warnings and miscellaneous compiler fixes
**Class 1 — applicable unchanged for the two surviving effective changes; reverted subchanges are not ports.**

The large commit message includes a series of changes and reversions. The final effective patch adds an explicit `.cpy_all_inputs = NULL` initializer to the RPC backend interface and an explicit template instantiation for `llama_model_loader::get_key<std::string>(const std::string&, ...)`. The fork's RPC interface lacks the trailing initializer, so the designated NULL initializer is relevant; template instantiation must be checked against the actual declaration/definition before applying. The commit's reverted cleanup/refactors must not be treated as effective changes.

Focused tests: build RPC backend and all supported compiler configurations; compile the explicit template instantiation; verify backend interface layout and RPC graph execution. Not ported.

### 11. `e7742f5281b139cbaf141afb4d4de1ca9820fdd8` — Inkling2 per-visit expert view names
**Class 3 — intentionally not applicable.**

Keeps original weight names on per-visit expert views so LoRA and imatrix lookup can find the base weights. Fork does not implement Inkling2 graph/model support, so this is model-specific and has no current consumer. Reassess only with Inkling2 support.

## Summary

- Class 1: 3 commits (grammar upper bound; quantizer candidate reuse; final effective ICC/RPC compiler fixes).
- Class 2: 7 commits (DFlash prompt KV prefill; IQ3_KS_R16 AVX2 correction; checkpoint/spill semantics; NEON KT quantization; MTMD self-speculation; opt-in O_DIRECT; MTMD no-mask FA provisional).
- Class 3: 1 commit (Inkling2 per-visit weight names).
- No code ports were made in this assessment cycle.
- Highest correctness priority: checkpoint/spill restore, IQ3_KS_R16 addressing, grammar constraints. Highest architectural risk: DFlash prefill and O_DIRECT because they intersect custom cache lifetimes, mmap and memory-pressure behavior.
- No main/dev integration occurred.

## Verification and blockers

- Read current `AGENTS.md` and `FORK_WORKFLOW.md` on dev and main; blob SHAs match.
- Compared upstream `02bc41b...` to `main`: 11 ahead, 0 behind. Latest commit search result is `e7742f5281b139cbaf141afb4d4de1ca9820fdd8`.
- Inspected upstream commit patches for all commits except MTMD FA commit `66d064...`; GitHub search exposed a malformed 39-character SHA and fetch_commit returned 422. This is explicitly provisional.
- Inspected fork source for grammar threshold, quantizer implementation, RPC backend initializer, server checkpoint restore/spill, MTMD server token filtering, model loader, and IQK files. Source-level checks do not replace a local diff/build.
- Local execution environment has no checkout (`/` is not a Git repository). `git ls-remote` fails because DNS cannot resolve github.com. Therefore no clean working tree or remotes could be established.
- CPU Release build, CTest, CUDA compile/runtime, AArch64/NEON build, model smoke, checkpoint spill tests, O_DIRECT tests, MTMD vision tests and numerical quantizer comparisons were not run.
- GitHub Actions were neither created nor used.
- Existing PR #13 is open/draft and based on dev. No duplicate PR was created. Current workflow also documents `upstream-sync` as the recurring integration lane; this assessment-only record is attached to the already-open intake branch, not merged into dev.
- Do not mark any code change ready or merge the PR until focused checks have run in a real checkout.