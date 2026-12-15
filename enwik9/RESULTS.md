# enwik9 — standalone qzip on blossominference (CPU only)

Results cover qzip and zstd levels 1, 11 and 22. A dash means not measured yet.
MB/s uses original bytes and decimal MB. Timings use RAM-backed files; differences are qzip minus the named baseline. Archive bytes include the framing used by each runner; framing and parallelism need not match.

[enwik9 dataset source](https://mattmahoney.net/dc/textdata.html)

## Benchmark VM and hardware

- Azure VM: `blossominference`, Spain Central; Ubuntu Server 24.04 LTS.
- CPU and memory: AMD EPYC 9V84; 40 vCPUs (40 guest cores, 1 thread per core), 320 GiB provisioned RAM.
- Storage: Timed files used RAM-backed storage (tmpfs), not the 128 GiB OS disk.

## enwik9

| Metric | qzip | zstd 1 | zstd 11 | zstd 22 | qzip − zstd 1 | qzip − zstd 11 | qzip − zstd 22 |
|---|---:|---:|---:|---:|---:|---:|---:|
| Archive size (bytes) | 237,207,195 | 356,830,677 | 266,235,872 | 222,704,533 | -119,623,482 | -29,028,677 | 14,502,662 |
| Bits per input byte | 1.897658 | 2.854645 | 2.129887 | 1.781636 | -0.956988 | -0.232229 | 0.116021 |
| Encode time (s) | 4.002241 | 1.188023 | 14.005709 | 210.311760 | 2.814218 | -10.003469 | -206.309519 |
| Decode time (s) | 8.315781 | 1.203118 | 1.033531 | 1.212997 | 7.112663 | 7.282250 | 7.102785 |
| Encode speed (MB/s) | 249.86 | 841.73 | 71.40 | 4.75 | -591.87 | 178.46 | 245.11 |
| Decode speed (MB/s) | 120.25 | 831.17 | 967.56 | 824.40 | -710.92 | -847.30 | -704.15 |

