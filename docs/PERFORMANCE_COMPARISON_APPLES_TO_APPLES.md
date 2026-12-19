# Apples-to-Apples Performance Comparison

I generated this snapshot automatically with `tests/benchmark_apples_to_apples.sh`.

- generated_utc: `2026-12-19T09:06:02Z`
- host: `runnervmee2he`
- kernel: `Linux 7.0.0-1024-azure x86_64`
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
| add.wrap (2-arg) | `tests/valid_add_v7.l0` | 481.0000 | 57.0000 | 8.4386 | 338.1800 ± 2.1968 | 338.3910 ± 0.6769 | 0.9994 | 0.65% | ok |
| sub.wrap (2-arg) | `tests/valid_sub.l0` | 677.0000 | 65.0000 | 10.4154 | 336.7573 ± 1.3904 | 339.7212 ± 0.9099 | 0.9913 | 0.41% | ok |
| mul.wrap (2-arg) | `tests/valid_mul.l0` | 629.0000 | 67.0000 | 9.3881 | 334.5481 ± 3.9352 | 346.3847 ± 2.0156 | 0.9658 | 1.18% | ok |
| and (2-arg) | `tests/valid_and.l0` | 559.0000 | 62.0000 | 9.0161 | 338.4555 ± 0.5905 | 339.4555 ± 2.8990 | 0.9971 | 0.17% | ok |
| xor (2-arg) | `tests/valid_xor.l0` | 747.0000 | 60.0000 | 12.4500 | 338.1508 ± 1.8603 | 341.5390 ± 1.9124 | 0.9901 | 0.55% | ok |
| cbr select (eq ? a : b) | `tests/valid_cbr_eq_select_v7.l0` | 540.0000 | 57.0000 | 9.4737 | 345.8879 ± 0.8516 | 335.5885 ± 2.4962 | 1.0307 | 0.25% | ok |
| memory roundtrip | `tests/valid_mem_roundtrip_v7.l0` | 439.0000 | 54.0000 | 8.1296 | 324.0034 ± 17.0843 | 336.6760 ± 16.5022 | 0.9624 | 5.27% | ok |
| call add (f0->f1) | `tests/valid_call_add_v7_lowered.l0` | 689.0000 | 62.0000 | 11.1129 | 337.3098 ± 1.5356 | 337.6772 ± 0.9464 | 0.9989 | 0.46% | ok |
| sum6 sysv | `tests/valid_sysv_abi_sum6_lowered.l0` | 423.0000 | 64.0000 | 6.6094 | 343.1833 ± 0.7166 | 343.3100 ± 2.7412 | 0.9996 | 0.21% | ok |

## Aggregate

| Metric | Value |
|---|---:|
| Geometric mean build ratio (L0/GCC) | 9.3070 |
| Geometric mean runtime ratio (L0/GCC) | 0.9926 |
| Kernels above runtime CI95 warning threshold | 0 |

## Interpretation

- This matrix is tighter than process-I/O comparisons because both variants use the same loop harness per kernel.
- Runtime ratio near 1.0 means parity; >1.0 favors L0; <1.0 favors GCC.
- CI95 is computed from trimmed samples when enough samples are available.
- Stability marks `warn` if L0 runtime CI95% exceeds the configured threshold.
- Build ratio reflects compiler throughput, not generated-code quality.
