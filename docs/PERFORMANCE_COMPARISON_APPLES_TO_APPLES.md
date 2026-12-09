# Apples-to-Apples Performance Comparison

I generated this snapshot automatically with `tests/benchmark_apples_to_apples.sh`.

- generated_utc: `2026-12-09T16:30:47Z`
- host: `runnervm5g69j`
- kernel: `Linux 7.0.0-1020-azure x86_64`
- l0c: `./bin/l0c`
- gcc: `gcc (Ubuntu 15.2.0-16ubuntu1) 15.2.0`
- cpu_model: `AMD EPYC 9V45 96-Core Processor`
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
| add.wrap (2-arg) | `tests/valid_add_v7.l0` | 769.0000 | 70.0000 | 10.9857 | 392.9434 ± 3.5917 | 395.1375 ± 0.6499 | 0.9944 | 0.91% | ok |
| sub.wrap (2-arg) | `tests/valid_sub.l0` | 733.0000 | 64.0000 | 11.4531 | 358.9577 ± 5.5513 | 358.9380 ± 5.3852 | 1.0001 | 1.55% | ok |
| mul.wrap (2-arg) | `tests/valid_mul.l0` | 714.0000 | 69.0000 | 10.3478 | 363.8392 ± 2.4987 | 363.3451 ± 4.5319 | 1.0014 | 0.69% | ok |
| and (2-arg) | `tests/valid_and.l0` | 714.0000 | 76.0000 | 9.3947 | 374.0759 ± 3.5554 | 372.3856 ± 1.1150 | 1.0045 | 0.95% | ok |
| xor (2-arg) | `tests/valid_xor.l0` | 740.0000 | 74.0000 | 10.0000 | 380.8152 ± 6.8009 | 384.5794 ± 6.4291 | 0.9902 | 1.79% | ok |
| cbr select (eq ? a : b) | `tests/valid_cbr_eq_select_v7.l0` | 634.0000 | 78.0000 | 8.1282 | 386.3214 ± 2.2534 | 383.2136 ± 2.7726 | 1.0081 | 0.58% | ok |
| memory roundtrip | `tests/valid_mem_roundtrip_v7.l0` | 808.0000 | 78.0000 | 10.3590 | 370.2958 ± 6.5767 | 374.6212 ± 4.3832 | 0.9885 | 1.78% | ok |
| call add (f0->f1) | `tests/valid_call_add_v7_lowered.l0` | 800.0000 | 75.0000 | 10.6667 | 381.2091 ± 2.4285 | 380.3184 ± 3.7194 | 1.0023 | 0.64% | ok |
| sum6 sysv | `tests/valid_sysv_abi_sum6_lowered.l0` | 714.0000 | 72.0000 | 9.9167 | 361.5291 ± 5.7024 | 363.8731 ± 15.6159 | 0.9936 | 1.58% | ok |

## Aggregate

| Metric | Value |
|---|---:|
| Geometric mean build ratio (L0/GCC) | 10.0956 |
| Geometric mean runtime ratio (L0/GCC) | 0.9981 |
| Kernels above runtime CI95 warning threshold | 0 |

## Interpretation

- This matrix is tighter than process-I/O comparisons because both variants use the same loop harness per kernel.
- Runtime ratio near 1.0 means parity; >1.0 favors L0; <1.0 favors GCC.
- CI95 is computed from trimmed samples when enough samples are available.
- Stability marks `warn` if L0 runtime CI95% exceeds the configured threshold.
- Build ratio reflects compiler throughput, not generated-code quality.
