# Apples-to-Apples Performance Comparison

I generated this snapshot automatically with `tests/benchmark_apples_to_apples.sh`.

- generated_utc: `2026-12-13T17:30:40Z`
- host: `runnervm5g69j`
- kernel: `Linux 7.0.0-1020-azure x86_64`
- l0c: `./bin/l0c`
- gcc: `gcc (Ubuntu 15.2.0-16ubuntu1) 15.2.0`
- cpu_model: `AMD EPYC 7763 64-Core Processor`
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
| add.wrap (2-arg) | `tests/valid_add_v7.l0` | 666.0000 | 58.0000 | 11.4828 | 352.3207 ± 0.8451 | 351.4521 ± 0.6033 | 1.0025 | 0.24% | ok |
| sub.wrap (2-arg) | `tests/valid_sub.l0` | 677.0000 | 58.0000 | 11.6724 | 347.3210 ± 1.2712 | 349.3962 ± 0.6997 | 0.9941 | 0.37% | ok |
| mul.wrap (2-arg) | `tests/valid_mul.l0` | 666.0000 | 58.0000 | 11.4828 | 351.8383 ± 1.3102 | 351.1741 ± 3.3401 | 1.0019 | 0.37% | ok |
| and (2-arg) | `tests/valid_and.l0` | 672.0000 | 58.0000 | 11.5862 | 352.1365 ± 0.6233 | 351.5217 ± 0.9117 | 1.0017 | 0.18% | ok |
| xor (2-arg) | `tests/valid_xor.l0` | 661.0000 | 58.0000 | 11.3966 | 351.3320 ± 0.6088 | 350.6382 ± 1.0583 | 1.0020 | 0.17% | ok |
| cbr select (eq ? a : b) | `tests/valid_cbr_eq_select_v7.l0` | 672.0000 | 58.0000 | 11.5862 | 348.0328 ± 1.6658 | 351.5154 ± 4.3813 | 0.9901 | 0.48% | ok |
| memory roundtrip | `tests/valid_mem_roundtrip_v7.l0` | 672.0000 | 59.0000 | 11.3898 | 348.9842 ± 1.5263 | 350.1102 ± 2.0624 | 0.9968 | 0.44% | ok |
| call add (f0->f1) | `tests/valid_call_add_v7_lowered.l0` | 666.0000 | 58.0000 | 11.4828 | 350.5187 ± 0.7677 | 351.7876 ± 1.1989 | 0.9964 | 0.22% | ok |
| sum6 sysv | `tests/valid_sysv_abi_sum6_lowered.l0` | 655.0000 | 56.0000 | 11.6964 | 349.7404 ± 1.3752 | 349.9722 ± 0.1317 | 0.9993 | 0.39% | ok |

## Aggregate

| Metric | Value |
|---|---:|
| Geometric mean build ratio (L0/GCC) | 11.5302 |
| Geometric mean runtime ratio (L0/GCC) | 0.9983 |
| Kernels above runtime CI95 warning threshold | 0 |

## Interpretation

- This matrix is tighter than process-I/O comparisons because both variants use the same loop harness per kernel.
- Runtime ratio near 1.0 means parity; >1.0 favors L0; <1.0 favors GCC.
- CI95 is computed from trimmed samples when enough samples are available.
- Stability marks `warn` if L0 runtime CI95% exceeds the configured threshold.
- Build ratio reflects compiler throughput, not generated-code quality.
