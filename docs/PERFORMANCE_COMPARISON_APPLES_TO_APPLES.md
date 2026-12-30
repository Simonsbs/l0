# Apples-to-Apples Performance Comparison

I generated this snapshot automatically with `tests/benchmark_apples_to_apples.sh`.

- generated_utc: `2026-12-30T10:39:10Z`
- host: `ip-10-0-140-53`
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
| add.wrap (2-arg) | `tests/valid_add_v7.l0` | 1142.0000 | 92.0000 | 12.4130 | 432.4900 ± 5.2079 | 432.1455 ± 13.5490 | 1.0008 | 1.20% | ok |
| sub.wrap (2-arg) | `tests/valid_sub.l0` | 1111.0000 | 92.0000 | 12.0761 | 437.5476 ± 8.4544 | 437.3712 ± 10.3119 | 1.0004 | 1.93% | ok |
| mul.wrap (2-arg) | `tests/valid_mul.l0` | 1111.0000 | 90.0000 | 12.3444 | 368.4933 ± 1.6216 | 370.9639 ± 0.7076 | 0.9933 | 0.44% | ok |
| and (2-arg) | `tests/valid_and.l0` | 1126.0000 | 90.0000 | 12.5111 | 442.0835 ± 9.9016 | 413.9204 ± 13.5754 | 1.0680 | 2.24% | ok |
| xor (2-arg) | `tests/valid_xor.l0` | 1095.0000 | 91.0000 | 12.0330 | 442.5944 ± 8.6944 | 417.4950 ± 7.6429 | 1.0601 | 1.96% | ok |
| cbr select (eq ? a : b) | `tests/valid_cbr_eq_select_v7.l0` | 1126.0000 | 92.0000 | 12.2391 | 450.6518 ± 0.8540 | 451.0369 ± 0.7190 | 0.9991 | 0.19% | ok |
| memory roundtrip | `tests/valid_mem_roundtrip_v7.l0` | 1095.0000 | 92.0000 | 11.9022 | 381.9024 ± 5.8550 | 455.5287 ± 1.4466 | 0.8384 | 1.53% | ok |
| call add (f0->f1) | `tests/valid_call_add_v7_lowered.l0` | 1025.0000 | 90.0000 | 11.3889 | 445.0350 ± 8.9868 | 448.2112 ± 3.3847 | 0.9929 | 2.02% | ok |
| sum6 sysv | `tests/valid_sysv_abi_sum6_lowered.l0` | 1025.0000 | 88.0000 | 11.6477 | 450.7974 ± 4.1791 | 416.1784 ± 4.9119 | 1.0832 | 0.93% | ok |

## Aggregate

| Metric | Value |
|---|---:|
| Geometric mean build ratio (L0/GCC) | 12.0567 |
| Geometric mean runtime ratio (L0/GCC) | 1.0016 |
| Kernels above runtime CI95 warning threshold | 0 |

## Interpretation

- This matrix is tighter than process-I/O comparisons because both variants use the same loop harness per kernel.
- Runtime ratio near 1.0 means parity; >1.0 favors L0; <1.0 favors GCC.
- CI95 is computed from trimmed samples when enough samples are available.
- Stability marks `warn` if L0 runtime CI95% exceeds the configured threshold.
- Build ratio reflects compiler throughput, not generated-code quality.
