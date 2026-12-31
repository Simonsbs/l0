# Apples-to-Apples Performance Comparison

I generated this snapshot automatically with `tests/benchmark_apples_to_apples.sh`.

- generated_utc: `2026-12-31T10:44:38Z`
- host: `runnervmee2he`
- kernel: `Linux 7.0.0-1024-azure x86_64`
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
| add.wrap (2-arg) | `tests/valid_add_v7.l0` | 640.0000 | 58.0000 | 11.0345 | 351.8130 ± 1.7906 | 352.5496 ± 1.4999 | 0.9979 | 0.51% | ok |
| sub.wrap (2-arg) | `tests/valid_sub.l0` | 640.0000 | 58.0000 | 11.0345 | 356.1627 ± 0.5804 | 357.4010 ± 1.2557 | 0.9965 | 0.16% | ok |
| mul.wrap (2-arg) | `tests/valid_mul.l0` | 645.0000 | 58.0000 | 11.1207 | 320.2422 ± 20.1550 | 323.4668 ± 29.5156 | 0.9900 | 6.29% | ok |
| and (2-arg) | `tests/valid_and.l0` | 634.0000 | 58.0000 | 10.9310 | 348.2686 ± 4.0416 | 350.1291 ± 4.9313 | 0.9947 | 1.16% | ok |
| xor (2-arg) | `tests/valid_xor.l0` | 640.0000 | 57.0000 | 11.2281 | 352.3843 ± 1.1497 | 354.7460 ± 1.1933 | 0.9933 | 0.33% | ok |
| cbr select (eq ? a : b) | `tests/valid_cbr_eq_select_v7.l0` | 655.0000 | 59.0000 | 11.1017 | 345.7838 ± 3.4594 | 346.5015 ± 1.6596 | 0.9979 | 1.00% | ok |
| memory roundtrip | `tests/valid_mem_roundtrip_v7.l0` | 645.0000 | 59.0000 | 10.9322 | 354.3791 ± 0.1348 | 354.5335 ± 0.4213 | 0.9996 | 0.04% | ok |
| call add (f0->f1) | `tests/valid_call_add_v7_lowered.l0` | 666.0000 | 59.0000 | 11.2881 | 354.4691 ± 4.6993 | 354.2763 ± 1.9494 | 1.0005 | 1.33% | ok |
| sum6 sysv | `tests/valid_sysv_abi_sum6_lowered.l0` | 629.0000 | 56.0000 | 11.2321 | 356.0718 ± 3.9468 | 355.5985 ± 1.4485 | 1.0013 | 1.11% | ok |

## Aggregate

| Metric | Value |
|---|---:|
| Geometric mean build ratio (L0/GCC) | 11.0996 |
| Geometric mean runtime ratio (L0/GCC) | 0.9968 |
| Kernels above runtime CI95 warning threshold | 0 |

## Interpretation

- This matrix is tighter than process-I/O comparisons because both variants use the same loop harness per kernel.
- Runtime ratio near 1.0 means parity; >1.0 favors L0; <1.0 favors GCC.
- CI95 is computed from trimmed samples when enough samples are available.
- Stability marks `warn` if L0 runtime CI95% exceeds the configured threshold.
- Build ratio reflects compiler throughput, not generated-code quality.
