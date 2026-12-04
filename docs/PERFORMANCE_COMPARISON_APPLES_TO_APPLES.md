# Apples-to-Apples Performance Comparison

I generated this snapshot automatically with `tests/benchmark_apples_to_apples.sh`.

- generated_utc: `2026-12-04T04:09:47Z`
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
| add.wrap (2-arg) | `tests/valid_add_v7.l0` | 747.0000 | 57.0000 | 13.1053 | 324.2562 ± 4.0571 | 324.6767 ± 0.9297 | 0.9987 | 1.25% | ok |
| sub.wrap (2-arg) | `tests/valid_sub.l0` | 733.0000 | 58.0000 | 12.6379 | 326.2495 ± 2.1607 | 322.5054 ± 4.1751 | 1.0116 | 0.66% | ok |
| mul.wrap (2-arg) | `tests/valid_mul.l0` | 655.0000 | 60.0000 | 10.9167 | 327.9972 ± 1.3171 | 337.5838 ± 1.3483 | 0.9716 | 0.40% | ok |
| and (2-arg) | `tests/valid_and.l0` | 519.0000 | 56.0000 | 9.2679 | 321.6344 ± 0.5791 | 323.1457 ± 1.4916 | 0.9953 | 0.18% | ok |
| xor (2-arg) | `tests/valid_xor.l0` | 526.0000 | 60.0000 | 8.7667 | 334.2503 ± 0.8217 | 336.7573 ± 1.4298 | 0.9926 | 0.25% | ok |
| cbr select (eq ? a : b) | `tests/valid_cbr_eq_select_v7.l0` | 547.0000 | 58.0000 | 9.4310 | 339.7389 ± 2.3710 | 331.2740 ± 1.1399 | 1.0256 | 0.70% | ok |
| memory roundtrip | `tests/valid_mem_roundtrip_v7.l0` | 655.0000 | 60.0000 | 10.9167 | 319.7546 ± 2.6973 | 318.9400 ± 3.0656 | 1.0026 | 0.84% | ok |
| call add (f0->f1) | `tests/valid_call_add_v7_lowered.l0` | 650.0000 | 59.0000 | 11.0169 | 321.7245 ± 0.5220 | 322.6759 ± 1.4696 | 0.9971 | 0.16% | ok |
| sum6 sysv | `tests/valid_sysv_abi_sum6_lowered.l0` | 689.0000 | 59.0000 | 11.6780 | 330.7858 ± 0.8427 | 330.9204 ± 0.6112 | 0.9996 | 0.25% | ok |

## Aggregate

| Metric | Value |
|---|---:|
| Geometric mean build ratio (L0/GCC) | 10.7677 |
| Geometric mean runtime ratio (L0/GCC) | 0.9993 |
| Kernels above runtime CI95 warning threshold | 0 |

## Interpretation

- This matrix is tighter than process-I/O comparisons because both variants use the same loop harness per kernel.
- Runtime ratio near 1.0 means parity; >1.0 favors L0; <1.0 favors GCC.
- CI95 is computed from trimmed samples when enough samples are available.
- Stability marks `warn` if L0 runtime CI95% exceeds the configured threshold.
- Build ratio reflects compiler throughput, not generated-code quality.
