# Apples-to-Apples Performance Comparison

I generated this snapshot automatically with `tests/benchmark_apples_to_apples.sh`.

- generated_utc: `2026-12-11T19:24:39Z`
- host: `runnervm5g69j`
- kernel: `Linux 7.0.0-1020-azure x86_64`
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
| add.wrap (2-arg) | `tests/valid_add_v7.l0` | 666.0000 | 59.0000 | 11.2881 | 324.6227 ± 0.5679 | 325.6022 ± 1.5108 | 0.9970 | 0.17% | ok |
| sub.wrap (2-arg) | `tests/valid_sub.l0` | 650.0000 | 60.0000 | 10.8333 | 325.1307 ± 0.7151 | 326.4076 ± 1.6131 | 0.9961 | 0.22% | ok |
| mul.wrap (2-arg) | `tests/valid_mul.l0` | 650.0000 | 60.0000 | 10.8333 | 320.5733 ± 1.5517 | 330.4836 ± 1.5392 | 0.9700 | 0.48% | ok |
| and (2-arg) | `tests/valid_and.l0` | 640.0000 | 63.0000 | 10.1587 | 330.4724 ± 1.5395 | 342.8279 ± 6.9830 | 0.9640 | 0.47% | ok |
| xor (2-arg) | `tests/valid_xor.l0` | 634.0000 | 63.0000 | 10.0635 | 331.3695 ± 0.2866 | 336.0678 ± 0.3798 | 0.9860 | 0.09% | ok |
| cbr select (eq ? a : b) | `tests/valid_cbr_eq_select_v7.l0` | 740.0000 | 64.0000 | 11.5625 | 335.1048 ± 1.2323 | 329.7861 ± 1.0152 | 1.0161 | 0.37% | ok |
| memory roundtrip | `tests/valid_mem_roundtrip_v7.l0` | 695.0000 | 64.0000 | 10.8594 | 329.1636 ± 0.6688 | 328.0303 ± 0.2262 | 1.0035 | 0.20% | ok |
| call add (f0->f1) | `tests/valid_call_add_v7_lowered.l0` | 733.0000 | 60.0000 | 12.2167 | 325.9500 ± 0.6331 | 324.9630 ± 0.7710 | 1.0030 | 0.19% | ok |
| sum6 sysv | `tests/valid_sysv_abi_sum6_lowered.l0` | 629.0000 | 58.0000 | 10.8448 | 336.6702 ± 0.8808 | 336.6644 ± 1.5491 | 1.0000 | 0.26% | ok |

## Aggregate

| Metric | Value |
|---|---:|
| Geometric mean build ratio (L0/GCC) | 10.9445 |
| Geometric mean runtime ratio (L0/GCC) | 0.9927 |
| Kernels above runtime CI95 warning threshold | 0 |

## Interpretation

- This matrix is tighter than process-I/O comparisons because both variants use the same loop harness per kernel.
- Runtime ratio near 1.0 means parity; >1.0 favors L0; <1.0 favors GCC.
- CI95 is computed from trimmed samples when enough samples are available.
- Stability marks `warn` if L0 runtime CI95% exceeds the configured threshold.
- Build ratio reflects compiler throughput, not generated-code quality.
