# Apples-to-Apples Performance Comparison

I generated this snapshot automatically with `tests/benchmark_apples_to_apples.sh`.

- generated_utc: `2026-12-06T11:47:08Z`
- host: `runnervm5g69j`
- kernel: `Linux 7.0.0-1020-azure x86_64`
- l0c: `./bin/l0c`
- gcc: `gcc (Ubuntu 15.2.0-16ubuntu1) 15.2.0`
- cpu_model: `AMD EPYC 9V45 96-Core Processor`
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
| add.wrap (2-arg) | `tests/valid_add_v7.l0` | 808.0000 | 71.0000 | 11.3803 | 378.8503 ± 2.2753 | 382.4707 ± 5.9181 | 0.9905 | 0.60% | ok |
| sub.wrap (2-arg) | `tests/valid_sub.l0` | 747.0000 | 70.0000 | 10.6714 | 391.0082 ± 1.6430 | 386.2068 ± 5.9873 | 1.0124 | 0.42% | ok |
| mul.wrap (2-arg) | `tests/valid_mul.l0` | 833.0000 | 75.0000 | 11.1067 | 392.4854 ± 1.8892 | 394.0930 ± 0.8009 | 0.9959 | 0.48% | ok |
| and (2-arg) | `tests/valid_and.l0` | 449.0000 | 77.0000 | 5.8312 | 380.7335 ± 5.7487 | 355.7670 ± 61.5182 | 1.0702 | 1.51% | ok |
| xor (2-arg) | `tests/valid_xor.l0` | 776.0000 | 77.0000 | 10.0779 | 386.7574 ± 6.8702 | 389.5965 ± 3.8103 | 0.9927 | 1.78% | ok |
| cbr select (eq ? a : b) | `tests/valid_cbr_eq_select_v7.l0` | 496.0000 | 79.0000 | 6.2785 | 394.3636 ± 4.0199 | 395.7059 ± 0.9862 | 0.9966 | 1.02% | ok |
| memory roundtrip | `tests/valid_mem_roundtrip_v7.l0` | 610.0000 | 73.0000 | 8.3562 | 367.8686 ± 6.9162 | 369.3434 ± 4.9700 | 0.9960 | 1.88% | ok |
| call add (f0->f1) | `tests/valid_call_add_v7_lowered.l0` | 769.0000 | 77.0000 | 9.9870 | 393.2440 ± 3.5021 | 392.4381 ± 2.4076 | 1.0021 | 0.89% | ok |
| sum6 sysv | `tests/valid_sysv_abi_sum6_lowered.l0` | 792.0000 | 74.0000 | 10.7027 | 382.2985 ± 4.1053 | 380.6668 ± 3.3562 | 1.0043 | 1.07% | ok |

## Aggregate

| Metric | Value |
|---|---:|
| Geometric mean build ratio (L0/GCC) | 9.1385 |
| Geometric mean runtime ratio (L0/GCC) | 1.0065 |
| Kernels above runtime CI95 warning threshold | 0 |

## Interpretation

- This matrix is tighter than process-I/O comparisons because both variants use the same loop harness per kernel.
- Runtime ratio near 1.0 means parity; >1.0 favors L0; <1.0 favors GCC.
- CI95 is computed from trimmed samples when enough samples are available.
- Stability marks `warn` if L0 runtime CI95% exceeds the configured threshold.
- Build ratio reflects compiler throughput, not generated-code quality.
