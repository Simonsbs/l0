# Apples-to-Apples Performance Comparison

I generated this snapshot automatically with `tests/benchmark_apples_to_apples.sh`.

- generated_utc: `2026-12-27T10:10:33Z`
- host: `runnervmee2he`
- kernel: `Linux 7.0.0-1024-azure x86_64`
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
| add.wrap (2-arg) | `tests/valid_add_v7.l0` | 666.0000 | 56.0000 | 11.8929 | 299.7936 ± 1.6739 | 299.2561 ± 0.5460 | 1.0018 | 0.56% | ok |
| sub.wrap (2-arg) | `tests/valid_sub.l0` | 683.0000 | 57.0000 | 11.9825 | 291.9557 ± 2.5068 | 287.9271 ± 3.5734 | 1.0140 | 0.86% | ok |
| mul.wrap (2-arg) | `tests/valid_mul.l0` | 655.0000 | 57.0000 | 11.4912 | 303.4829 ± 3.1119 | 303.0779 ± 1.1983 | 1.0013 | 1.03% | ok |
| and (2-arg) | `tests/valid_and.l0` | 661.0000 | 55.0000 | 12.0182 | 281.1142 ± 7.1462 | 280.7061 ± 5.6009 | 1.0015 | 2.54% | ok |
| xor (2-arg) | `tests/valid_xor.l0` | 655.0000 | 58.0000 | 11.2931 | 293.8621 ± 2.6216 | 292.3315 ± 3.0166 | 1.0052 | 0.89% | ok |
| cbr select (eq ? a : b) | `tests/valid_cbr_eq_select_v7.l0` | 661.0000 | 53.0000 | 12.4717 | 276.7799 ± 1.5589 | 276.2827 ± 2.1790 | 1.0018 | 0.56% | ok |
| memory roundtrip | `tests/valid_mem_roundtrip_v7.l0` | 645.0000 | 53.0000 | 12.1698 | 292.7697 ± 3.1945 | 294.2561 ± 1.3290 | 0.9949 | 1.09% | ok |
| call add (f0->f1) | `tests/valid_call_add_v7_lowered.l0` | 640.0000 | 57.0000 | 11.2281 | 296.4851 ± 2.1907 | 296.0491 ± 0.5418 | 1.0015 | 0.74% | ok |
| sum6 sysv | `tests/valid_sysv_abi_sum6_lowered.l0` | 650.0000 | 55.0000 | 11.8182 | 303.0121 ± 2.0738 | 302.5005 ± 1.6859 | 1.0017 | 0.68% | ok |

## Aggregate

| Metric | Value |
|---|---:|
| Geometric mean build ratio (L0/GCC) | 11.8120 |
| Geometric mean runtime ratio (L0/GCC) | 1.0026 |
| Kernels above runtime CI95 warning threshold | 0 |

## Interpretation

- This matrix is tighter than process-I/O comparisons because both variants use the same loop harness per kernel.
- Runtime ratio near 1.0 means parity; >1.0 favors L0; <1.0 favors GCC.
- CI95 is computed from trimmed samples when enough samples are available.
- Stability marks `warn` if L0 runtime CI95% exceeds the configured threshold.
- Build ratio reflects compiler throughput, not generated-code quality.
