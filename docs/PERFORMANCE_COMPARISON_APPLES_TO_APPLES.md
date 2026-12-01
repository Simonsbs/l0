# Apples-to-Apples Performance Comparison

I generated this snapshot automatically with `tests/benchmark_apples_to_apples.sh`.

- generated_utc: `2026-12-01T20:55:47Z`
- host: `runnervm3lb7s`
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
| add.wrap (2-arg) | `tests/valid_add_v7.l0` | 191.0000 | 43.0000 | 4.4419 | 327.2169 ± 1.4721 | 326.8610 ± 0.3366 | 1.0011 | 0.45% | ok |
| sub.wrap (2-arg) | `tests/valid_sub.l0` | 720.0000 | 53.0000 | 13.5849 | 328.5821 ± 0.4725 | 333.9303 ± 1.3973 | 0.9840 | 0.14% | ok |
| mul.wrap (2-arg) | `tests/valid_mul.l0` | 264.0000 | 32.0000 | 8.2500 | 330.1596 ± 0.5402 | 339.8394 ± 1.3589 | 0.9715 | 0.16% | ok |
| and (2-arg) | `tests/valid_and.l0` | 563.0000 | 49.0000 | 11.4898 | 330.1428 ± 1.3101 | 332.1246 ± 1.1556 | 0.9940 | 0.40% | ok |
| xor (2-arg) | `tests/valid_xor.l0` | 634.0000 | 43.0000 | 14.7442 | 331.1223 ± 1.5364 | 333.1159 ± 1.3789 | 0.9940 | 0.46% | ok |
| cbr select (eq ? a : b) | `tests/valid_cbr_eq_select_v7.l0` | 291.0000 | 49.0000 | 5.9388 | 333.2637 ± 1.4643 | 325.2498 ± 0.9750 | 1.0246 | 0.44% | ok |
| memory roundtrip | `tests/valid_mem_roundtrip_v7.l0` | 337.0000 | 54.0000 | 6.2407 | 327.7165 ± 0.8466 | 327.9146 ± 0.3194 | 0.9994 | 0.26% | ok |
| call add (f0->f1) | `tests/valid_call_add_v7_lowered.l0` | 467.0000 | 48.0000 | 9.7292 | 330.3662 ± 1.6528 | 327.1895 ± 2.9114 | 1.0097 | 0.50% | ok |
| sum6 sysv | `tests/valid_sysv_abi_sum6_lowered.l0` | 372.0000 | 51.0000 | 7.2941 | 333.9874 ± 9.0379 | 336.0157 ± 35.2053 | 0.9940 | 2.71% | ok |

## Aggregate

| Metric | Value |
|---|---:|
| Geometric mean build ratio (L0/GCC) | 8.4593 |
| Geometric mean runtime ratio (L0/GCC) | 0.9968 |
| Kernels above runtime CI95 warning threshold | 0 |

## Interpretation

- This matrix is tighter than process-I/O comparisons because both variants use the same loop harness per kernel.
- Runtime ratio near 1.0 means parity; >1.0 favors L0; <1.0 favors GCC.
- CI95 is computed from trimmed samples when enough samples are available.
- Stability marks `warn` if L0 runtime CI95% exceeds the configured threshold.
- Build ratio reflects compiler throughput, not generated-code quality.
