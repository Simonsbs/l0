# Apples-to-Apples Performance Comparison

I generated this snapshot automatically with `tests/benchmark_apples_to_apples.sh`.

- generated_utc: `2026-12-24T10:13:59Z`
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
| add.wrap (2-arg) | `tests/valid_add_v7.l0` | 761.0000 | 60.0000 | 12.6833 | 337.9460 ± 8.9352 | 335.6346 ± 3.0446 | 1.0069 | 2.64% | ok |
| sub.wrap (2-arg) | `tests/valid_sub.l0` | 754.0000 | 60.0000 | 12.5667 | 337.3215 ± 0.9243 | 339.2079 ± 4.1235 | 0.9944 | 0.27% | ok |
| mul.wrap (2-arg) | `tests/valid_mul.l0` | 733.0000 | 61.0000 | 12.0164 | 332.8718 ± 2.6491 | 331.6340 ± 1.2466 | 1.0037 | 0.80% | ok |
| and (2-arg) | `tests/valid_and.l0` | 761.0000 | 61.0000 | 12.4754 | 357.6497 ± 0.6627 | 352.2762 ± 0.5860 | 1.0153 | 0.19% | ok |
| xor (2-arg) | `tests/valid_xor.l0` | 769.0000 | 67.0000 | 11.4776 | 345.2764 ± 6.7960 | 346.8399 ± 3.2537 | 0.9955 | 1.97% | ok |
| cbr select (eq ? a : b) | `tests/valid_cbr_eq_select_v7.l0` | 776.0000 | 67.0000 | 11.5821 | 358.3190 ± 0.4295 | 353.1425 ± 1.8936 | 1.0147 | 0.12% | ok |
| memory roundtrip | `tests/valid_mem_roundtrip_v7.l0` | 740.0000 | 67.0000 | 11.0448 | 342.1193 ± 2.9303 | 346.9015 ± 2.9422 | 0.9862 | 0.86% | ok |
| call add (f0->f1) | `tests/valid_call_add_v7_lowered.l0` | 761.0000 | 62.0000 | 12.2742 | 348.7785 ± 4.1458 | 350.8524 ± 1.7150 | 0.9941 | 1.19% | ok |
| sum6 sysv | `tests/valid_sysv_abi_sum6_lowered.l0` | 747.0000 | 62.0000 | 12.0484 | 343.9630 ± 4.1724 | 351.1047 ± 9.5670 | 0.9797 | 1.21% | ok |

## Aggregate

| Metric | Value |
|---|---:|
| Geometric mean build ratio (L0/GCC) | 12.0073 |
| Geometric mean runtime ratio (L0/GCC) | 0.9989 |
| Kernels above runtime CI95 warning threshold | 0 |

## Interpretation

- This matrix is tighter than process-I/O comparisons because both variants use the same loop harness per kernel.
- Runtime ratio near 1.0 means parity; >1.0 favors L0; <1.0 favors GCC.
- CI95 is computed from trimmed samples when enough samples are available.
- Stability marks `warn` if L0 runtime CI95% exceeds the configured threshold.
- Build ratio reflects compiler throughput, not generated-code quality.
