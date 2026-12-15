# Apples-to-Apples Performance Comparison

I generated this snapshot automatically with `tests/benchmark_apples_to_apples.sh`.

- generated_utc: `2026-12-15T22:57:39Z`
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
| add.wrap (2-arg) | `tests/valid_add_v7.l0` | 441.0000 | 53.0000 | 8.3208 | 336.4788 ± 0.6309 | 336.6006 ± 0.8521 | 0.9996 | 0.19% | ok |
| sub.wrap (2-arg) | `tests/valid_sub.l0` | 583.0000 | 54.0000 | 10.7963 | 335.5885 ± 2.4791 | 339.8394 ± 1.7696 | 0.9875 | 0.74% | ok |
| mul.wrap (2-arg) | `tests/valid_mul.l0` | 187.0000 | 60.0000 | 3.1167 | 334.0731 ± 1.4000 | 345.0141 ± 1.3308 | 0.9683 | 0.42% | ok |
| and (2-arg) | `tests/valid_and.l0` | 640.0000 | 46.0000 | 13.9130 | 336.8328 ± 0.6458 | 340.4436 ± 0.7527 | 0.9894 | 0.19% | ok |
| xor (2-arg) | `tests/valid_xor.l0` | 601.0000 | 55.0000 | 10.9273 | 335.9810 ± 0.4269 | 340.7822 ± 1.1472 | 0.9859 | 0.13% | ok |
| cbr select (eq ? a : b) | `tests/valid_cbr_eq_select_v7.l0` | 666.0000 | 63.0000 | 10.5714 | 337.4322 ± 2.3566 | 332.3676 ± 0.9691 | 1.0152 | 0.70% | ok |
| memory roundtrip | `tests/valid_mem_roundtrip_v7.l0` | 571.0000 | 64.0000 | 8.9219 | 333.0647 ± 2.6406 | 333.0875 ± 2.6039 | 0.9999 | 0.79% | ok |
| call add (f0->f1) | `tests/valid_call_add_v7_lowered.l0` | 588.0000 | 64.0000 | 9.1875 | 334.9612 ± 1.0964 | 335.9117 ± 1.1841 | 0.9972 | 0.33% | ok |
| sum6 sysv | `tests/valid_sysv_abi_sum6_lowered.l0` | 720.0000 | 60.0000 | 12.0000 | 346.4093 ± 4.1501 | 340.2953 ± 3.3696 | 1.0180 | 1.20% | ok |

## Aggregate

| Metric | Value |
|---|---:|
| Geometric mean build ratio (L0/GCC) | 9.1342 |
| Geometric mean runtime ratio (L0/GCC) | 0.9956 |
| Kernels above runtime CI95 warning threshold | 0 |

## Interpretation

- This matrix is tighter than process-I/O comparisons because both variants use the same loop harness per kernel.
- Runtime ratio near 1.0 means parity; >1.0 favors L0; <1.0 favors GCC.
- CI95 is computed from trimmed samples when enough samples are available.
- Stability marks `warn` if L0 runtime CI95% exceeds the configured threshold.
- Build ratio reflects compiler throughput, not generated-code quality.
