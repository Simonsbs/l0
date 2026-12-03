# Apples-to-Apples Performance Comparison

I generated this snapshot automatically with `tests/benchmark_apples_to_apples.sh`.

- generated_utc: `2026-12-03T02:04:54Z`
- host: `runnervm5g69j`
- kernel: `Linux 7.0.0-1020-azure x86_64`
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
| add.wrap (2-arg) | `tests/valid_add_v7.l0` | 625.0000 | 51.0000 | 12.2549 | 340.7525 ± 0.8119 | 341.8858 ± 0.4881 | 0.9967 | 0.24% | ok |
| sub.wrap (2-arg) | `tests/valid_sub.l0` | 634.0000 | 51.0000 | 12.4314 | 329.2912 ± 1.0623 | 326.8391 ± 2.6157 | 1.0075 | 0.32% | ok |
| mul.wrap (2-arg) | `tests/valid_mul.l0` | 625.0000 | 51.0000 | 12.2549 | 326.8391 ± 0.8171 | 327.8045 ± 0.0495 | 0.9971 | 0.25% | ok |
| and (2-arg) | `tests/valid_and.l0` | 592.0000 | 51.0000 | 11.6078 | 339.5086 ± 3.2513 | 344.8131 ± 2.1353 | 0.9846 | 0.96% | ok |
| xor (2-arg) | `tests/valid_xor.l0` | 583.0000 | 50.0000 | 11.6600 | 337.7590 ± 2.6887 | 338.8019 ± 3.3222 | 0.9969 | 0.80% | ok |
| cbr select (eq ? a : b) | `tests/valid_cbr_eq_select_v7.l0` | 615.0000 | 53.0000 | 11.6038 | 335.4674 ± 3.4433 | 334.1017 ± 2.0439 | 1.0041 | 1.03% | ok |
| memory roundtrip | `tests/valid_mem_roundtrip_v7.l0` | 620.0000 | 52.0000 | 11.9231 | 329.0194 ± 4.8741 | 336.0851 ± 1.7078 | 0.9790 | 1.48% | ok |
| call add (f0->f1) | `tests/valid_call_add_v7_lowered.l0` | 640.0000 | 53.0000 | 12.0755 | 337.6597 ± 1.7320 | 339.6739 ± 1.5660 | 0.9941 | 0.51% | ok |
| sum6 sysv | `tests/valid_sysv_abi_sum6_lowered.l0` | 601.0000 | 50.0000 | 12.0200 | 332.4638 ± 0.6700 | 331.5608 ± 0.6588 | 1.0027 | 0.20% | ok |

## Aggregate

| Metric | Value |
|---|---:|
| Geometric mean build ratio (L0/GCC) | 11.9778 |
| Geometric mean runtime ratio (L0/GCC) | 0.9958 |
| Kernels above runtime CI95 warning threshold | 0 |

## Interpretation

- This matrix is tighter than process-I/O comparisons because both variants use the same loop harness per kernel.
- Runtime ratio near 1.0 means parity; >1.0 favors L0; <1.0 favors GCC.
- CI95 is computed from trimmed samples when enough samples are available.
- Stability marks `warn` if L0 runtime CI95% exceeds the configured threshold.
- Build ratio reflects compiler throughput, not generated-code quality.
