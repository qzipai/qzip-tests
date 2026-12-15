# Compression benchmark environment

The [enwik9 speed report](enwik9-ok/RESULTS-speed.md) and [UCID speed report](ucid-ok/RESULTS-speed.md) use the same Azure VM for CPU-only measurements.

- VM: `blossominference`, Spain Central; Ubuntu Server 24.04 LTS.
- CPU: AMD EPYC 9V84, 40 vCPUs (40 guest cores, one thread per core).
- RAM: 320 GiB provisioned.
- Storage: Timed runs used RAM-backed files (`tmpfs`), not the 128 GiB OS disk.