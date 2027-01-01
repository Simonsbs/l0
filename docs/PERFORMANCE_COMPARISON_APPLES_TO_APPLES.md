# Apples-to-Apples Performance Comparison

I generated this snapshot automatically with `tests/benchmark_apples_to_apples.sh`.

- generated_utc: `2027-01-01T10:57:38Z`
- host: `runnervmtxfie`
- kernel: `Linux 7.0.0-1024-azure x86_64`
- l0c: `./bin/l0c`
- gcc: `gcc (Ubuntu 15.2.0-16ubuntu1) 15.2.0`
- cpu_model: `INTEL(R) XEON(R) PLATINUM 8573C`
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
| add.wrap (2-arg) | `tests/valid_add_v7.l0` | 720.0000 | 66.0000 | 10.9091 | 470.0096 ± 3.4578 | 479.7301 ± 7.4437 | 0.9797 | 0.74% | ok |
| sub.wrap (2-arg) | `tests/valid_sub.l0` | 571.0000 | 67.0000 | 8.5224 | 488.8190 ± 10.9398 | 492.9893 ± 9.8598 | 0.9915 | 2.24% | ok |
| mul.wrap (2-arg) | `tests/valid_mul.l0` | 683.0000 | 61.0000 | 11.1967 | 474.2091 ± 4.5099 | 497.0669 ± 2.3326 | 0.9540 | 0.95% | ok |
| and (2-arg) | `tests/valid_and.l0` | 720.0000 | 59.0000 | 12.2034 | 470.0322 ± 4.8482 | 505.1272 ± 8.8681 | 0.9305 | 1.03% | ok |
| xor (2-arg) | `tests/valid_xor.l0` | 606.0000 | 65.0000 | 9.3231 | 467.3442 ± 7.0060 | 514.4270 ± 9.2786 | 0.9085 | 1.50% | ok |
| cbr select (eq ? a : b) | `tests/valid_cbr_eq_select_v7.l0` | 714.0000 | 67.0000 | 10.6567 | 482.0864 ± 28.6227 | 475.5600 ± 1.7751 | 1.0137 | 5.94% | ok |
| memory roundtrip | `tests/valid_mem_roundtrip_v7.l0` | 740.0000 | 69.0000 | 10.7246 | 472.8429 ± 3.2288 | 473.0262 ± 1.6593 | 0.9996 | 0.68% | ok |
| call add (f0->f1) | `tests/valid_call_add_v7_lowered.l0` | 761.0000 | 66.0000 | 11.5303 | 486.1664 ± 6.8646 | 483.2554 ± 6.6661 | 1.0060 | 1.41% | ok |
| sum6 sysv | `tests/valid_sysv_abi_sum6_lowered.l0` | 740.0000 | 66.0000 | 11.2121 | 477.3966 ± 1.3573 | 476.5696 ± 6.2704 | 1.0017 | 0.28% | ok |

## Aggregate

| Metric | Value |
|---|---:|
| Geometric mean build ratio (L0/GCC) | 10.6415 |
| Geometric mean runtime ratio (L0/GCC) | 0.9755 |
| Kernels above runtime CI95 warning threshold | 0 |

## Interpretation

- This matrix is tighter than process-I/O comparisons because both variants use the same loop harness per kernel.
- Runtime ratio near 1.0 means parity; >1.0 favors L0; <1.0 favors GCC.
- CI95 is computed from trimmed samples when enough samples are available.
- Stability marks `warn` if L0 runtime CI95% exceeds the configured threshold.
- Build ratio reflects compiler throughput, not generated-code quality.
