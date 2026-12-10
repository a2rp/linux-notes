# Chapter 048: Performance Monitoring — CPU, Memory, Disk, and Network

## Goals

Collect baseline system measurements, use common monitors, distinguish symptoms from bottlenecks, and avoid changing limits before identifying the cause.

## 1. Measure before changing

Performance is relative to workload and expectations. Collect a baseline during normal operation, then compare it with the problem period. Record time, workload, and recent changes. One high reading is not enough to diagnose a bottleneck.

## 2. CPU and load

~~~bash
uptime
top
~~~

uptime reports elapsed time and load averages. Load average is not simply CPU percentage; it includes runnable and uninterruptible tasks. Interpret it relative to CPU count and workload.

top shows changing process and CPU information. Press q to quit. Other tools such as vmstat or mpstat may be available.

## 3. Memory

~~~bash
free -h
~~~

Linux uses available memory for caches that can be reclaimed. “Used” memory alone does not always mean a problem; examine available memory, swap activity, and application behavior.

## 4. Disk performance and capacity

df shows capacity; iostat, if installed, can show device activity. du identifies directory usage but not necessarily latency. A slow application may be limited by storage latency, queueing, filesystem state, or a remote volume.

Avoid running benchmarks on production storage without approval; they can consume resources or affect workloads.

## 5. Network performance

Check interface counters and sockets with ip -s link and ss. Network throughput, packet loss, DNS latency, firewall rules, and application response are different measurements. Use authorized tests and baseline comparisons.

## 6. Exercises

1. Why compare measurements with a baseline?
2. Does load average equal CPU percentage?
3. Does high used memory always mean an outage?
4. What does df measure?
5. Why avoid benchmarks on production storage?
6. Name two network performance factors.
7. What should be recorded with a performance sample?

### Answers

1. Normal workloads differ, and a baseline reveals what changed.
2. No. It reflects runnable and some uninterruptible tasks and must be interpreted relative to CPU count.
3. No. Linux uses reclaimable caches; inspect available memory and pressure.
4. Filesystem space usage and capacity.
5. Benchmarks can consume resources or disturb application workloads.
6. Packet loss, throughput, DNS latency, network path, firewall, or application response time.
7. Timestamp, workload, system context, recent changes, and measured values.

## 7. Hands-on challenge

Capture a read-only snapshot of CPU count, load, memory, filesystem usage, and interface statistics. Do not run benchmarks or change limits.

### Example solution

~~~bash
nproc
uptime
free -h
df -h
ip -s link
~~~

Compare output later under a similar workload. Redact host and network identifiers before sharing.

## Key takeaways

- Define expected performance and gather a baseline.
- CPU load, memory use, storage capacity, and network latency are different signals.
- Interpret metrics in workload context.
- Avoid heavy tests on production systems without authorization.
- Change one factor at a time after identifying evidence.

## Further reading

- [Linux performance documentation](https://docs.kernel.org/admin-guide/)
- [procps-ng documentation](https://gitlab.com/procps-ng/procps)
- [sysstat documentation](https://sysstat.github.io/)
