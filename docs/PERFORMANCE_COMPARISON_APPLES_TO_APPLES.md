# Apples-to-Apples Performance Comparison

I generated this snapshot automatically with `tests/benchmark_apples_to_apples.sh`.

- generated_utc: `2026-12-07T13:12:45Z`
- host: `ip-10-0-138-178`
- kernel: `Linux 7.0.0-1018-aws x86_64`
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
| add.wrap (2-arg) | `tests/valid_add_v7.l0` | 1111.0000 | 91.0000 | 12.2088 | 438.2348 ± 2.8728 | 446.5919 ± 4.4731 | 0.9813 | 0.66% | ok |
| sub.wrap (2-arg) | `tests/valid_sub.l0` | 1111.0000 | 91.0000 | 12.2088 | 434.9169 ± 13.8120 | 428.5330 ± 6.9498 | 1.0149 | 3.18% | ok |
| mul.wrap (2-arg) | `tests/valid_mul.l0` | 1111.0000 | 91.0000 | 12.2088 | 364.8246 ± 1.9331 | 364.8655 ± 0.2210 | 0.9999 | 0.53% | ok |
| and (2-arg) | `tests/valid_and.l0` | 1095.0000 | 89.0000 | 12.3034 | 442.6045 ± 4.8761 | 403.7134 ± 1.6793 | 1.0963 | 1.10% | ok |
| xor (2-arg) | `tests/valid_xor.l0` | 1095.0000 | 90.0000 | 12.1667 | 440.8462 ± 10.0829 | 422.9283 ± 1.1460 | 1.0424 | 2.29% | ok |
| cbr select (eq ? a : b) | `tests/valid_cbr_eq_select_v7.l0` | 1095.0000 | 92.0000 | 11.9022 | 445.0958 ± 0.9288 | 435.6445 ± 2.8698 | 1.0217 | 0.21% | ok |
| memory roundtrip | `tests/valid_mem_roundtrip_v7.l0` | 1111.0000 | 92.0000 | 12.0761 | 380.1851 ± 2.0867 | 446.4898 ± 5.3838 | 0.8515 | 0.55% | ok |
| call add (f0->f1) | `tests/valid_call_add_v7_lowered.l0` | 1126.0000 | 91.0000 | 12.3736 | 431.9162 ± 5.9197 | 441.3742 ± 7.9544 | 0.9786 | 1.37% | ok |
| sum6 sysv | `tests/valid_sysv_abi_sum6_lowered.l0` | 1111.0000 | 89.0000 | 12.4831 | 443.4083 ± 6.8048 | 430.4408 ± 7.0952 | 1.0301 | 1.53% | ok |

## Aggregate

| Metric | Value |
|---|---:|
| Geometric mean build ratio (L0/GCC) | 12.2136 |
| Geometric mean runtime ratio (L0/GCC) | 0.9998 |
| Kernels above runtime CI95 warning threshold | 0 |

## Interpretation

- This matrix is tighter than process-I/O comparisons because both variants use the same loop harness per kernel.
- Runtime ratio near 1.0 means parity; >1.0 favors L0; <1.0 favors GCC.
- CI95 is computed from trimmed samples when enough samples are available.
- Stability marks `warn` if L0 runtime CI95% exceeds the configured threshold.
- Build ratio reflects compiler throughput, not generated-code quality.
