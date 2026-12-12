# Apples-to-Apples Performance Comparison

I generated this snapshot automatically with `tests/benchmark_apples_to_apples.sh`.

- generated_utc: `2026-12-12T18:01:21Z`
- host: `runnervm5g69j`
- kernel: `Linux 7.0.0-1020-azure x86_64`
- l0c: `./bin/l0c`
- gcc: `gcc (Ubuntu 15.2.0-16ubuntu1) 15.2.0`
- cpu_model: `AMD EPYC 9V74 80-Core Processor`
- cpu_topology: `CPU(s)=4 Thread(s) per core=2 Core(s) per socket=2 Socket(s)=1`
- cpu_affinity: `0`
- build iterations per sample: `80`
- build samples per kernel: `3`
- runtime iterations per sample: `5000000`
- runtime samples per kernel: `5`
- warmup runs per kernel: `1`
- outlier_trim_count_per_side: `1`
- runtime_ci95_warn_threshold_pct: `20`

## Method

I compare multiple equivalent `f0(uint64_t,uint64_t,uint64_t,uint64_t,uint64_t,uint64_t)->uint64_t` implementations:
- L0: each listed fixture built via `l0c build-elf`
- GCC: generated equivalent C function built with `gcc -O2 -c`
- Runtime harness: same assembly `_start` loop calling `f0` with fixed args for both variants
- Runtime metric: median Mops/s across samples + CI95 on sample mean
- Build metric: median build throughput (ops/s) across samples
- Machine-readable artifact: `docs/PERFORMANCE_COMPARISON_APPLES_TO_APPLES.json`

## Per-Kernel Results

| Kernel | L0 fixture | Build ops/s L0 (median) | Build ops/s GCC (median) | Build ratio L0/GCC | Runtime Mops/s L0 (median ± CI95) | Runtime Mops/s GCC (median ± CI95) | Runtime ratio L0/GCC | CI95% L0 | Stability |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| add.wrap (2-arg) | `tests/valid_add_v7.l0` | 533.0000 | 62.0000 | 8.5968 | 335.3638 ± 2.9718 | 336.3919 ± 1.5443 | 0.9969 | 0.89% | ok |
| sub.wrap (2-arg) | `tests/valid_sub.l0` | 297.0000 | 64.0000 | 4.6406 | 337.7181 ± 2.6271 | 339.0312 ± 4.2617 | 0.9961 | 0.78% | ok |
| mul.wrap (2-arg) | `tests/valid_mul.l0` | 509.0000 | 43.0000 | 11.8372 | 334.5939 ± 2.4206 | 345.8511 ± 1.5515 | 0.9675 | 0.72% | ok |
| and (2-arg) | `tests/valid_and.l0` | 727.0000 | 57.0000 | 12.7544 | 331.9665 ± 2.5907 | 337.9460 ± 0.7907 | 0.9823 | 0.78% | ok |
| xor (2-arg) | `tests/valid_xor.l0` | 487.0000 | 64.0000 | 7.6094 | 337.2574 ± 1.6281 | 340.8119 ± 1.5344 | 0.9896 | 0.48% | ok |
| cbr select (eq ? a : b) | `tests/valid_cbr_eq_select_v7.l0` | 439.0000 | 62.0000 | 7.0806 | 343.5818 ± 2.8284 | 337.2982 ± 1.2043 | 1.0186 | 0.82% | ok |
| memory roundtrip | `tests/valid_mem_roundtrip_v7.l0` | 439.0000 | 65.0000 | 6.7538 | 337.2283 ± 0.1647 | 336.3745 ± 1.4567 | 1.0025 | 0.05% | ok |
| call add (f0->f1) | `tests/valid_call_add_v7_lowered.l0` | 597.0000 | 64.0000 | 9.3281 | 335.6173 ± 1.3079 | 336.5426 ± 0.7510 | 0.9973 | 0.39% | ok |
| sum6 sysv | `tests/valid_sysv_abi_sum6_lowered.l0` | 701.0000 | 66.0000 | 10.6212 | 345.2337 ± 0.1623 | 346.2558 ± 2.0408 | 0.9970 | 0.05% | ok |

## Aggregate

| Metric | Value |
|---|---:|
| Geometric mean build ratio (L0/GCC) | 8.4393 |
| Geometric mean runtime ratio (L0/GCC) | 0.9941 |
| Kernels above runtime CI95 warning threshold | 0 |

## Interpretation

- This matrix is tighter than process-I/O comparisons because both variants use the same loop harness per kernel.
- Runtime ratio near 1.0 means parity; >1.0 favors L0; <1.0 favors GCC.
- CI95 is computed from trimmed samples when enough samples are available.
- Stability marks `warn` if L0 runtime CI95% exceeds the configured threshold.
- Build ratio reflects compiler throughput, not generated-code quality.
