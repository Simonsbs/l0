# Apples-to-Apples Performance Comparison

I generated this snapshot automatically with `tests/benchmark_apples_to_apples.sh`.

- generated_utc: `2026-12-29T10:51:51Z`
- host: `ip-10-0-132-176`
- kernel: `Linux 7.0.0-1021-aws x86_64`
- l0c: `./bin/l0c`
- gcc: `gcc (Ubuntu 15.2.0-16ubuntu1) 15.2.0`
- cpu_model: `Intel(R) Xeon(R) 6975P-C`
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
| add.wrap (2-arg) | `tests/valid_add_v7.l0` | 1126.0000 | 90.0000 | 12.5111 | 432.1169 ± 10.2395 | 431.8016 ± 5.8058 | 1.0007 | 2.37% | ok |
| sub.wrap (2-arg) | `tests/valid_sub.l0` | 1126.0000 | 89.0000 | 12.6517 | 437.9106 ± 4.1034 | 385.9626 ± 18.1095 | 1.1346 | 0.94% | ok |
| mul.wrap (2-arg) | `tests/valid_mul.l0` | 1111.0000 | 89.0000 | 12.4831 | 358.9709 ± 1.0570 | 360.2222 ± 0.7636 | 0.9965 | 0.29% | ok |
| and (2-arg) | `tests/valid_and.l0` | 1025.0000 | 84.0000 | 12.2024 | 436.7941 ± 6.4795 | 391.0473 ± 9.5856 | 1.1170 | 1.48% | ok |
| xor (2-arg) | `tests/valid_xor.l0` | 1111.0000 | 88.0000 | 12.6250 | 414.0608 ± 9.5969 | 405.9623 ± 3.0585 | 1.0199 | 2.32% | ok |
| cbr select (eq ? a : b) | `tests/valid_cbr_eq_select_v7.l0` | 1081.0000 | 89.0000 | 12.1461 | 439.7049 ± 5.5737 | 432.2603 ± 3.7321 | 1.0172 | 1.27% | ok |
| memory roundtrip | `tests/valid_mem_roundtrip_v7.l0` | 1126.0000 | 90.0000 | 12.5111 | 386.4360 ± 2.1356 | 443.5493 ± 2.3745 | 0.8712 | 0.55% | ok |
| call add (f0->f1) | `tests/valid_call_add_v7_lowered.l0` | 1111.0000 | 88.0000 | 12.6250 | 436.3940 ± 7.2095 | 427.1927 ± 3.8301 | 1.0215 | 1.65% | ok |
| sum6 sysv | `tests/valid_sysv_abi_sum6_lowered.l0` | 1000.0000 | 85.0000 | 11.7647 | 443.2373 ± 7.4840 | 408.9629 ± 8.8289 | 1.0838 | 1.69% | ok |

## Aggregate

| Metric | Value |
|---|---:|
| Geometric mean build ratio (L0/GCC) | 12.3879 |
| Geometric mean runtime ratio (L0/GCC) | 1.0264 |
| Kernels above runtime CI95 warning threshold | 0 |

## Interpretation

- This matrix is tighter than process-I/O comparisons because both variants use the same loop harness per kernel.
- Runtime ratio near 1.0 means parity; >1.0 favors L0; <1.0 favors GCC.
- CI95 is computed from trimmed samples when enough samples are available.
- Stability marks `warn` if L0 runtime CI95% exceeds the configured threshold.
- Build ratio reflects compiler throughput, not generated-code quality.
