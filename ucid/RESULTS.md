# ucid — standalone qzip on blossominference (CPU only)

Both UCID inputs have complete results for qzip and zstd levels 1, 11 and 22. A dash means not measured yet.
MB/s uses original bytes and decimal MB. Timings use RAM-backed files; differences are qzip minus the named baseline. Archive bytes include the framing used by each runner; framing and parallelism need not match.

[UCID dataset source (QUALINET)](https://qualinet.github.io/databases/image/uncompressed_colour_image_database_ucid/)

## Benchmark VM and hardware

- Azure VM: `blossominference`, Spain Central; Ubuntu Server 24.04 LTS.
- CPU and memory: AMD EPYC 9V84; 40 vCPUs (40 guest cores, 1 thread per core), 320 GiB provisioned RAM.
- Storage: Timed files used RAM-backed storage (tmpfs), not the 128 GiB OS disk.

Each input concatenates all members in filename order, without separators or tar headers. As in enwik9, qzip uses 32 consecutive frames; zstd uses ten balanced blocks, four concurrent workers, and a 48-byte enclosing header. Input preparation and final SHA-256 checks are outside the timers.

## ucid-rgb

1,338 files, 789,184,512 original bytes.

| Metric | qzip | zstd 1 | zstd 11 | zstd 22 | qzip − zstd 1 | qzip − zstd 11 | qzip − zstd 22 |
|---|---:|---:|---:|---:|---:|---:|---:|
| Archive size (bytes) | 601,495,009 | 694,975,011 | 655,303,824 | 605,807,710 | -93,480,002 | -53,808,815 | -4,312,701 |
| Bits per input byte | 6.097383 | 7.044994 | 6.642845 | 6.141101 | -0.947611 | -0.545462 | -0.043718 |
| Encode time (s) | 2.586572 | 0.941414 | 7.520510 | 79.114349 | 1.645158 | -4.933938 | -76.527777 |
| Decode time (s) | 4.888919 | 1.258347 | 1.312610 | 1.699866 | 3.630572 | 3.576310 | 3.189053 |
| Encode speed (MB/s) | 305.11 | 838.30 | 104.94 | 9.98 | -533.19 | 200.17 | 295.13 |
| Decode speed (MB/s) | 161.42 | 627.16 | 601.23 | 464.26 | -465.74 | -439.81 | -302.84 |

## ucid-tiff

1,338 files, 790,076,871 original bytes.

| Metric | qzip | zstd 1 | zstd 11 | zstd 22 | qzip − zstd 1 | qzip − zstd 11 | qzip − zstd 22 |
|---|---:|---:|---:|---:|---:|---:|---:|
| Archive size (bytes) | 602,269,722 | 696,408,205 | 655,573,700 | 606,227,059 | -94,138,483 | -53,303,978 | -3,957,337 |
| Bits per input byte | 6.098340 | 7.051549 | 6.638075 | 6.138411 | -0.953208 | -0.539735 | -0.040070 |
| Encode time (s) | 2.652959 | 0.953976 | 7.341406 | 80.683242 | 1.698983 | -4.688446 | -78.030283 |
| Decode time (s) | 4.963777 | 1.269693 | 1.295351 | 1.655292 | 3.694084 | 3.668427 | 3.308485 |
| Encode speed (MB/s) | 297.81 | 828.19 | 107.62 | 9.79 | -530.38 | 190.19 | 288.02 |
| Decode speed (MB/s) | 159.17 | 622.26 | 609.93 | 477.30 | -463.09 | -450.76 | -318.14 |

