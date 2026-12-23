# Changelog

## 0.7.6

- Fix disk stats being discarded for every disk when fewer I/Os were in flight than at the previous measurement. In a per-minute result, `ios_currently_in_progress` is now the number of I/Os in flight at the next measurement, not a rate.

## 0.7.5

- Fix disk usaged reporting call (internally `df`) error output appearing in the host application's logs on Alpine-based images.

## 0.7.4

- Fix `timeout` behavior discrepancies between GNU coreutils and BusyBox. Previously, on Alpine-based containers running without a proper init process, BusyBox's `timeout` left a zombie process after each collection round. This fix replaces `timeout` binary with a native Rust polling loop.

## 0.7.3

- Add a 5s timeout to disk space reporting calls, which were missed in 0.7.2.

## 0.7.2

- Add a 5s timeout to disk usage reporting calls to prevent blocking the calling thread when a mounted filesystem is unresponsive.

## 0.7.1

- Weigh all CPU usage measurements by the number of CPUs.

## 0.7.0

- Add an optional CPU share parameter to `cpu::cgroup::read()`. Use it to calculate the cgroups quota instead of the CPU count.

## 0.6.0

- Normalize CPU metrics for cgroups v1 systems. When we can detect how many CPUs there are set up in the container's limits, we will normalize the CPU percentages to a maximum of 100%. This is a breaking change.
- Support fractional CPUs for cgroups v2 metrics. Previously a CPU count of 0.5 would be interpreted as 1 CPU. Now it will be correctly seen as half a CPU.

## 0.5.4

- Fix disk usage returning a Vec with no entries on Alpine Linux when the `df --local` command fails.

## 0.5.3

- Support disk usage reporting (using `df`) on Alpine Linux.
- When a disk mountpoint has no inodes usage percentage, skip the mountpoint, and report the inodes information successfully for the inodes that do have an inodes usage percentage.

## 0.5.2

- Normalize CPU usage percentages for cgroups v2 systems

## 0.5.1

- Add support for CPU total usage for `/proc` based systems (VMs).

## 0.5.0

- Add support for cgroups v2 in CPU and memory metrics
- Change memory metrics struct to allow for values being optional

## 0.4.3

- Add shared memory metric function `Memory.shmem()`.

## 0.4.2

- Support shared memory metric. For containers only cgroups v1 is supported.

## 0.2.0

* Initial support for containers
