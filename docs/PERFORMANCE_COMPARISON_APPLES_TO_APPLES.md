# Apples-to-Apples Performance Comparison

I generated this snapshot automatically with `tests/benchmark_apples_to_apples.sh`.

- generated_utc: `2026-12-17T09:42:24Z`
- host: `ip-10-0-130-162`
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
| add.wrap (2-arg) | `tests/valid_add_v7.l0` | 1159.0000 | 92.0000 | 12.5978 | 431.7634 ± 5.0987 | 435.5474 ± 4.3194 | 0.9913 | 1.18% | ok |
| sub.wrap (2-arg) | `tests/valid_sub.l0` | 1111.0000 | 92.0000 | 12.0761 | 443.0060 ± 3.8380 | 421.6318 ± 9.3257 | 1.0507 | 0.87% | ok |
| mul.wrap (2-arg) | `tests/valid_mul.l0` | 1126.0000 | 92.0000 | 12.2391 | 369.1410 ± 0.5024 | 369.4832 ± 0.5229 | 0.9991 | 0.14% | ok |
| and (2-arg) | `tests/valid_and.l0` | 1142.0000 | 92.0000 | 12.4130 | 435.0429 ± 10.9582 | 422.4709 ± 7.9021 | 1.0298 | 2.52% | ok |
| xor (2-arg) | `tests/valid_xor.l0` | 1111.0000 | 92.0000 | 12.0761 | 448.2626 ± 4.3207 | 390.7500 ± 6.7980 | 1.1472 | 0.96% | ok |
| cbr select (eq ? a : b) | `tests/valid_cbr_eq_select_v7.l0` | 1142.0000 | 93.0000 | 12.2796 | 441.1150 ± 5.7626 | 437.0287 ± 6.0806 | 1.0094 | 1.31% | ok |
| memory roundtrip | `tests/valid_mem_roundtrip_v7.l0` | 1159.0000 | 94.0000 | 12.3298 | 387.9790 ± 2.9938 | 445.8273 ± 5.1422 | 0.8702 | 0.77% | ok |
| call add (f0->f1) | `tests/valid_call_add_v7_lowered.l0` | 1126.0000 | 92.0000 | 12.2391 | 435.7417 ± 9.0233 | 430.9632 ± 9.7535 | 1.0111 | 2.07% | ok |
| sum6 sysv | `tests/valid_sysv_abi_sum6_lowered.l0` | 1126.0000 | 89.0000 | 12.6517 | 446.3470 ± 9.8611 | 430.6876 ± 2.9784 | 1.0364 | 2.21% | ok |

## Aggregate

| Metric | Value |
|---|---:|
| Geometric mean build ratio (L0/GCC) | 12.3210 |
| Geometric mean runtime ratio (L0/GCC) | 1.0138 |
| Kernels above runtime CI95 warning threshold | 0 |

## Interpretation

- This matrix is tighter than process-I/O comparisons because both variants use the same loop harness per kernel.
- Runtime ratio near 1.0 means parity; >1.0 favors L0; <1.0 favors GCC.
- CI95 is computed from trimmed samples when enough samples are available.
- Stability marks `warn` if L0 runtime CI95% exceeds the configured threshold.
- Build ratio reflects compiler throughput, not generated-code quality.
