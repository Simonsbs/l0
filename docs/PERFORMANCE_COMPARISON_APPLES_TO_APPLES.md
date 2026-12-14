# Apples-to-Apples Performance Comparison

I generated this snapshot automatically with `tests/benchmark_apples_to_apples.sh`.

- generated_utc: `2026-12-14T19:01:27Z`
- host: `ip-10-0-131-112`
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
| add.wrap (2-arg) | `tests/valid_add_v7.l0` | 1095.0000 | 88.0000 | 12.4432 | 444.1848 ± 1.0438 | 433.7483 ± 9.0558 | 1.0241 | 0.23% | ok |
| sub.wrap (2-arg) | `tests/valid_sub.l0` | 1025.0000 | 87.0000 | 11.7816 | 435.6639 ± 6.8196 | 386.5584 ± 3.1656 | 1.1270 | 1.57% | ok |
| mul.wrap (2-arg) | `tests/valid_mul.l0` | 1095.0000 | 88.0000 | 12.4432 | 358.7138 ± 0.9504 | 358.1087 ± 1.2876 | 1.0017 | 0.26% | ok |
| and (2-arg) | `tests/valid_and.l0` | 1038.0000 | 87.0000 | 11.9310 | 437.1852 ± 5.2202 | 385.7034 ± 6.5515 | 1.1335 | 1.19% | ok |
| xor (2-arg) | `tests/valid_xor.l0` | 1126.0000 | 88.0000 | 12.7955 | 445.7358 ± 7.3001 | 409.6835 ± 4.7225 | 1.0880 | 1.64% | ok |
| cbr select (eq ? a : b) | `tests/valid_cbr_eq_select_v7.l0` | 1081.0000 | 89.0000 | 12.1461 | 442.7048 ± 1.8872 | 443.2071 ± 2.2648 | 0.9989 | 0.43% | ok |
| memory roundtrip | `tests/valid_mem_roundtrip_v7.l0` | 1038.0000 | 89.0000 | 11.6629 | 384.3675 ± 2.3682 | 441.0453 ± 3.2769 | 0.8715 | 0.62% | ok |
| call add (f0->f1) | `tests/valid_call_add_v7_lowered.l0` | 1025.0000 | 88.0000 | 11.6477 | 441.6736 ± 0.8326 | 424.2051 ± 2.7857 | 1.0412 | 0.19% | ok |
| sum6 sysv | `tests/valid_sysv_abi_sum6_lowered.l0` | 1081.0000 | 87.0000 | 12.4253 | 435.4114 ± 0.4973 | 412.2952 ± 3.6607 | 1.0561 | 0.11% | ok |

## Aggregate

| Metric | Value |
|---|---:|
| Geometric mean build ratio (L0/GCC) | 12.1357 |
| Geometric mean runtime ratio (L0/GCC) | 1.0352 |
| Kernels above runtime CI95 warning threshold | 0 |

## Interpretation

- This matrix is tighter than process-I/O comparisons because both variants use the same loop harness per kernel.
- Runtime ratio near 1.0 means parity; >1.0 favors L0; <1.0 favors GCC.
- CI95 is computed from trimmed samples when enough samples are available.
- Stability marks `warn` if L0 runtime CI95% exceeds the configured threshold.
- Build ratio reflects compiler throughput, not generated-code quality.
