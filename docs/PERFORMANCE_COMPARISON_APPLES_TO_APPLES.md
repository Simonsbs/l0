# Apples-to-Apples Performance Comparison

I generated this snapshot automatically with `tests/benchmark_apples_to_apples.sh`.

- generated_utc: `2026-12-28T11:18:00Z`
- host: `runnervmee2he`
- kernel: `Linux 7.0.0-1024-azure x86_64`
- l0c: `./bin/l0c`
- gcc: `gcc (Ubuntu 15.2.0-16ubuntu1) 15.2.0`
- cpu_model: `INTEL(R) XEON(R) PLATINUM 8573C`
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
| add.wrap (2-arg) | `tests/valid_add_v7.l0` | 707.0000 | 69.0000 | 10.2464 | 479.4474 ± 3.9921 | 472.8887 ± 5.7167 | 1.0139 | 0.83% | ok |
| sub.wrap (2-arg) | `tests/valid_sub.l0` | 740.0000 | 69.0000 | 10.7246 | 477.1750 ± 3.0825 | 498.3606 ± 3.7714 | 0.9575 | 0.65% | ok |
| mul.wrap (2-arg) | `tests/valid_mul.l0` | 672.0000 | 64.0000 | 10.5000 | 478.0978 ± 0.5264 | 478.2031 ± 8.1071 | 0.9998 | 0.11% | ok |
| and (2-arg) | `tests/valid_and.l0` | 740.0000 | 68.0000 | 10.8824 | 479.5416 ± 3.1973 | 492.7033 ± 4.9494 | 0.9733 | 0.67% | ok |
| xor (2-arg) | `tests/valid_xor.l0` | 740.0000 | 68.0000 | 10.8824 | 469.5351 ± 6.7102 | 483.4348 ± 3.5192 | 0.9712 | 1.43% | ok |
| cbr select (eq ? a : b) | `tests/valid_cbr_eq_select_v7.l0` | 720.0000 | 70.0000 | 10.2857 | 491.6986 ± 8.3514 | 475.0395 ± 2.7126 | 1.0351 | 1.70% | ok |
| memory roundtrip | `tests/valid_mem_roundtrip_v7.l0` | 733.0000 | 69.0000 | 10.6232 | 470.0322 ± 0.5424 | 478.8010 ± 1.0876 | 0.9817 | 0.12% | ok |
| call add (f0->f1) | `tests/valid_call_add_v7_lowered.l0` | 733.0000 | 68.0000 | 10.7794 | 476.1513 ± 4.6619 | 475.3980 ± 5.5712 | 1.0016 | 0.98% | ok |
| sum6 sysv | `tests/valid_sysv_abi_sum6_lowered.l0` | 727.0000 | 67.0000 | 10.8507 | 471.3594 ± 8.0233 | 484.6945 ± 3.6953 | 0.9725 | 1.70% | ok |

## Aggregate

| Metric | Value |
|---|---:|
| Geometric mean build ratio (L0/GCC) | 10.6391 |
| Geometric mean runtime ratio (L0/GCC) | 0.9893 |
| Kernels above runtime CI95 warning threshold | 0 |

## Interpretation

- This matrix is tighter than process-I/O comparisons because both variants use the same loop harness per kernel.
- Runtime ratio near 1.0 means parity; >1.0 favors L0; <1.0 favors GCC.
- CI95 is computed from trimmed samples when enough samples are available.
- Stability marks `warn` if L0 runtime CI95% exceeds the configured threshold.
- Build ratio reflects compiler throughput, not generated-code quality.
