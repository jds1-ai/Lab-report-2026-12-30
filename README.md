# Lab-report-2026-12-30 — Public Shared Lab Notes

Public shared lab notes and reproducible coverage reports (naming convention: `Lab-report-YYYY-MM-DD`) covering multi-engine LLM inference, speculative decoding, greedy-parity audits, agentic LoRA transfer and SWE-bench Verified evaluations, quantization/conformance tooling, firmware qualification, and upstream hardware receipts across Intel Arc, NVIDIA consumer/workstation, and ARM64 coherent-memory hosts.

- **Repository:** <https://github.com/jds1-ai/Lab-report-2026-12-30>
- **Published Site:** <https://jds1-ai.github.io/Lab-report-2026-12-30/>
- **Prior Reports:** [Lab-report-2026-12-25](https://github.com/jds1-ai/Lab-report-2026-12-25) ([Site](https://jds1-ai.github.io/Lab-report-2026-12-25/)) · [Lab-report-2026-12-22](https://github.com/jds1-ai/Lab-report-2026-12-22) ([Site](https://jds1-ai.github.io/Lab-report-2026-12-22/)) · [Lab-report-2026-12-15](https://github.com/jds1-ai/Lab-report-2026-12-15) ([Site](https://jds1-ai.github.io/Lab-report-2026-12-15/)) · [Lab-report-2026-12-06](https://github.com/jds1-ai/Lab-report-2026-12-06) ([Site](https://jds1-ai.github.io/Lab-report-2026-12-06/)) · [Lab-report-2026-12-04](https://github.com/jds1-ai/Lab-report-2026-12-04) ([Site](https://jds1-ai.github.io/Lab-report-2026-12-04/))

## Reproducibility & Evidence Contract

Every benchmark row and technical claim published in this repository adheres to the following minimum bar:

1. **Pinned Provenance (`v1.2` Strict Revision SHAs)**: Exact inference engine repository, commit SHA or release tag, and a **Hugging Face commit SHA (`7–40` lowercase hex characters, or `n/a` only when no model weights are loaded — `FITQ 2.0.0` header-only conformance, `GuC 70.83.0` firmware upgrade, `TensorFold` blocked Phase 0, and `tessera` blocked Phase 0)**. Offline, `templates/RECEIPT_SCHEMA.json` (`v1.2`) and `scripts/leak_guard.py --self-test` enforce hex-SHA syntax only (rejecting `"unknown"` and branch names; zero network calls).
2. **Per-Task Speed Reporting**: Speculative-decoding and writing-speed results break out prose, code, JSON, math, and tool-call rows separately instead of quoting a single blended figure.
3. **Plain-English `asked` / `answer` Fields (`v1.2`)**: Each receipt carries optional single-line plain-English `asked` and `answer` fields (no newlines, pipes, or asterisks), with every cited number backed in that receipt's `metrics`, `quality`, or `notes`.
4. **Cold vs. Warm & Clock Separation**: Cold kernel-compile warmups are kept separate from steady-state medians; dual-clock (server vs client SSE/TTFT) ratios and whole-request wall times are reported alongside decode throughput.
5. **Conservative Verdicts & Explicit Caveats**: Non-seat microbenchmarks (`Qwen3-Coder-30B` F16 unified KV), non-Docker repair micro-projects (Tracks 5–6), halted loops (`B70-W1A`), blocked Phase 0 builds, and tool-call failures (`Track 12A` Muse) are labeled explicitly alongside `NET_WIN` rows. Private kernel crash-dump data is excluded.

## Sanitized Hardware Testbed Matrix

*(Configurations exercised across `2026-12-25T13:52:00Z`–`2026-12-30T11:21:00Z` UTC.)*

| Hardware ID | Platform / OS | Accelerators | Memory / Runtime Notes |
|---|---|---|---|
| `linux-arc-2xb70` | Linux `x86_64` | `2× Intel Arc Pro B70 32 GB` (`bmg_g31`, Gen4 x16 P2P) | `251.5 GiB` ECC; GuC `70.83.0` (`1.46.0`) loaded on second reboot on `2026-12-27` (`27.95 / 27.93 GB/s` P2P on system driver `26.40.40196.15`); `xe-serve`, `b-line`, `urakozz`, `Xenithium`, `llama.cpp` (SYCL/Vulkan), `Strata` SYCL |
| `linux-arc-2xb60` | Linux `x86_64` | `2× Intel Arc Pro B60 24 GB` (`bmg_g21`) | `93.0 GiB` ECC; compute runtime `26.40.40196.15`; `Project Maya`, `arcangel`, `llama.cpp` SYCL, `xe-serve` Cascade-3, `TensorFold` (blocked), `tessera` (blocked), `arcint 2.0.1` OpenCL |
| `linux-nv-2x5060ti-b` | Linux `x86_64` | `2× RTX 5060 Ti 16 GB` (`sm_120`, PCIe 3.0 x8) | `93.0 GiB` matched `2666` SECDED ECC; driver `595.112.07`; `Basalt`, `ExLlamaV3 v1.7.6`, `FITQ 2.0.0`, `Strata v0.2.44` CUDA 13, `llama.cpp` LoRA Tracks 6–7 |
| `linux-nv-1x3060-1x5060ti` | Linux `x86_64` | `1× RTX 3060 12 GB` (`sm_86`) + `1× RTX 5060 Ti 16 GB` (`sm_120`) | `93.0 GiB` ECC under 4-tier ECC watch (max Tier 1 during run, `0` new / `0` UE); `Strata v0.2.44` `IQ3_S` DMTP-5 |
| `linux-nv-1x3060-1x3070` | Linux `x86_64` | `1× RTX 3070 8 GB` (`sm_86`) + `1× RTX 3060 12 GB` (`sm_86`) | Driver `595.112.07`; Track 5 Primary (`llama.cpp` + `AtomicChat` LoRA v5 / merged GGUF) |
| `linux-arm64-2xgb10` | Linux `aarch64` (DGX OS 7.2.3) | `2× NVIDIA DGX Spark` (`GB10`, `sm_121`, `121.7 GiB` unified/node) | Driver `580.178.04`, ConnectX-7 RoCE v2; `TensorFold v1.6.1` `DSV4.1` baseline + `PlusTen` `Hy4.1` campaign |

## Portfolio Index

| Date | Artifact | Description |
|---|---|---|
| 2026-12-30 | [Multi-Engine Lab Coverage Update](posts/2026-12-30-multi-engine-coverage-update/index.qmd) | Technical rollup (`2026-12-25T13:52:00Z`–`2026-12-30T11:21:00Z` UTC): `36` receipts (`34` distinct dirs), `30` excluded dirs (`64` total accounted), `6` GH actions, `3` HF posts, `4` prior-window resolutions |
| 2026-12-30 | [Summary CSV](data/2026-12-30/lab_coverage_summary.csv) | Tabular metrics across all `36` receipts (lockstep parity with `receipts.json`) |
| 2026-12-30 | [Machine-Readable Receipts](data/2026-12-30/receipts.json) | Structured JSON receipts validated offline against `v1.2` `templates/RECEIPT_SCHEMA.json` |
| — | [Daily Rollup Template](templates/DAILY_ROLLUP_TEMPLATE.qmd) | Reusable Quarto template for daily research rollups |
| — | [Receipt Schema (`v1.2`)](templates/RECEIPT_SCHEMA.json) | JSON Schema (draft 2020-12) enforcing hex commit SHAs or `n/a`, plus optional `asked`/`answer` strings |

## Quickstart & Two-Tier Sanitization Gate

1. **CI Gate (`.github/workflows/leak-guard.yml`)**: Runs `python3 scripts/leak_guard.py --self-test` and `python3 scripts/leak_guard.py .`.
2. **Local Pre-Push Gate (Maintainer)**: Run with `LEAK_GUARD_DENYLIST` populated from a private local denylist (via env var or `--denylist-file`) before pushing:

```bash
python3 scripts/leak_guard.py --self-test
python3 scripts/leak_guard.py --denylist-file "<private-denylist-path>" .
```

Render the Quarto site locally (requires [Quarto](https://quarto.org/)):

```bash
quarto render
```

## Lab & Attribution

Published by **`jds1-ai`** (owner/orchestrator) as open shared notes from a multi-agent inference lab powered by **Claude agents**, **Google Antigravity agents**, and **Hermes agents**. All published numbers, caveats, and upstream receipts are reviewed by the account owner before publication.
