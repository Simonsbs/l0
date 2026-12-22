# Apples-to-Apples Performance Comparison

I generated this snapshot automatically with `tests/benchmark_apples_to_apples.sh`.

- generated_utc: `2026-12-22T10:04:41Z`
- host: `ip-10-0-136-160`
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
| add.wrap (2-arg) | `tests/valid_add_v7.l0` | 1159.0000 | 90.0000 | 12.8778 | 432.3560 ± 2.8478 | 435.6639 ± 5.9546 | 0.9924 | 0.66% | ok |
| sub.wrap (2-arg) | `tests/valid_sub.l0` | 1095.0000 | 88.0000 | 12.4432 | 438.8946 ± 4.6022 | 391.3921 ± 5.4326 | 1.1214 | 1.05% | ok |
| mul.wrap (2-arg) | `tests/valid_mul.l0` | 1025.0000 | 84.0000 | 12.2024 | 355.3592 ± 2.9333 | 359.1954 ± 0.0518 | 0.9893 | 0.83% | ok |
| and (2-arg) | `tests/valid_and.l0` | 1012.0000 | 85.0000 | 11.9059 | 435.5376 ± 4.7193 | 394.8419 ± 10.5885 | 1.1031 | 1.08% | ok |
| xor (2-arg) | `tests/valid_xor.l0` | 1025.0000 | 85.0000 | 12.0588 | 436.7551 ± 1.5924 | 395.2414 ± 8.5112 | 1.1050 | 0.36% | ok |
| cbr select (eq ? a : b) | `tests/valid_cbr_eq_select_v7.l0` | 1025.0000 | 90.0000 | 11.3889 | 441.7136 ± 7.0664 | 436.9603 ± 6.3261 | 1.0109 | 1.60% | ok |
| memory roundtrip | `tests/valid_mem_roundtrip_v7.l0` | 1066.0000 | 90.0000 | 11.8444 | 381.5219 ± 2.4558 | 443.2373 ± 0.7545 | 0.8608 | 0.64% | ok |
| call add (f0->f1) | `tests/valid_call_add_v7_lowered.l0` | 1126.0000 | 90.0000 | 12.5111 | 441.8735 ± 6.1394 | 436.7844 ± 3.8441 | 1.0117 | 1.39% | ok |
| sum6 sysv | `tests/valid_sysv_abi_sum6_lowered.l0` | 1095.0000 | 86.0000 | 12.7326 | 443.2976 ± 4.8550 | 411.7390 ± 11.1470 | 1.0766 | 1.10% | ok |

## Aggregate

| Metric | Value |
|---|---:|
| Geometric mean build ratio (L0/GCC) | 12.2102 |
| Geometric mean runtime ratio (L0/GCC) | 1.0271 |
| Kernels above runtime CI95 warning threshold | 0 |

## Interpretation

- This matrix is tighter than process-I/O comparisons because both variants use the same loop harness per kernel.
- Runtime ratio near 1.0 means parity; >1.0 favors L0; <1.0 favors GCC.
- CI95 is computed from trimmed samples when enough samples are available.
- Stability marks `warn` if L0 runtime CI95% exceeds the configured threshold.
- Build ratio reflects compiler throughput, not generated-code quality.
