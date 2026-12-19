# Linux Troubleshooting Command Cheat-Sheet

TikTok USDS Round 1 (networking / Linux / troubleshooting). Companion to `interview-prep-networking-linux.md`.

**How to use it in the room:** name the command, say what column or line you are reading, and say what it would tell you. "I'd run `vmstat 1` and look at `r` against the core count, and at `wa` and `b`" beats a list of tool names.

---

## 0. First 60 seconds on any box (Brendan Gregg's checklist)

```bash
uptime                      # load trend: 1/5/15 min, compare to nproc
dmesg -T | tail             # OOM kills, disk errors, conntrack full, segfaults
vmstat 1 5                  # r, b, si/so, us/sy/wa/st at a glance
mpstat -P ALL 1 3           # one core pinned? steal? softirq?
pidstat 1 3                 # which process is burning CPU
iostat -xz 1 3              # disk latency (await) and queue (aqu-sz)
free -h                     # look at "available", not "free"
sar -n DEV 1 3              # NIC throughput vs line rate
sar -n TCP,ETCP 1 3         # retransmits, active/passive opens
top                         # sanity check; press 1 for per-CPU
```

---

## 1. CPU / load

```bash
uptime; nproc; lscpu                 # load vs core count
cat /proc/loadavg                    # also: running/total tasks, last PID
vmstat 1                             # r > nCPU = CPU saturation; b = blocked on I/O
mpstat -P ALL 1                      # %usr %sys %iowait %soft %steal per core
pidstat -u 1                         # per-process CPU over time
pidstat -w 1                         # cswch/s (voluntary) vs nvcswch/s (involuntary)
top -H -p <pid>                      # per-thread CPU inside one process
ps -eLf | wc -l                      # total threads on the box
cat /proc/pressure/cpu               # PSI: % of time tasks waited for CPU (avg10/60/300)
sar -u 1; sar -q 1                   # CPU and run-queue; sar -f /var/log/sa/saDD for history
perf top                             # hottest functions, system-wide
perf record -g -p <pid> -- sleep 30; perf report   # profile one process
```

**Tells**
- **Load high, CPU idle** → Linux load counts D-state (uninterruptible) tasks. Check `vmstat` `b` and `ps -eo stat,pid,wchan:32,cmd | awk '$1 ~ /D/'`. Usually disk or NFS.
- **One core at 100%, others idle** → single-threaded hot spot or one IRQ pinned to one core.
- **High `%sys`** → syscall storm, lock contention, or memory reclaim. Follow with `strace -c -p <pid>` and `perf top`.
- **High `%steal`** → hypervisor is giving your vCPUs to someone else (noisy neighbor).
- **High `%soft`** → network packet processing (softirq). Check NIC queues and `/proc/softirqs`.
- **High involuntary context switches** → CPU contention or cgroup throttling (see section 7).

---

## 2. Memory

```bash
free -h                              # "available" = what can be used without swapping
vmstat 1                             # si/so non-zero = actively swapping (bad)
grep -E 'MemAvailable|Dirty|Slab|SReclaimable|SUnreclaim|Committed_AS|CommitLimit|Swap' /proc/meminfo
ps aux --sort=-rss | head            # biggest resident processes
grep -E 'VmRSS|VmSwap|Threads' /proc/<pid>/status
cat /proc/<pid>/smaps_rollup         # RSS/PSS/swap breakdown for one process
pmap -x <pid> | tail -1              # total mapped vs resident
slabtop -o | head                    # kernel memory (dentry/inode caches)
cat /proc/pressure/memory            # PSI: time stalled on memory (reclaim)
sar -B 1                             # pgscand/s > 0 = direct reclaim (latency spikes)
dmesg -T | grep -iE 'oom|killed process'
journalctl -k | grep -i oom
cat /proc/<pid>/oom_score /proc/<pid>/oom_score_adj
```

**Tells**
- **Low "free", high buff/cache** → normal. Page cache is reclaimable. Not a leak.
- **Leak** → RSS grows steadily over hours/days and never plateaus. Sample `VmRSS` over time.
- **Host OOM vs container OOM** → `dmesg` says "Out of memory: Killed process" (host) or "Memory cgroup out of memory" (cgroup limit hit). Different fixes.
- **`SUnreclaim` large and growing** → kernel slab leak, not your app.
- **Direct reclaim (`pgscand`)** → allocations stall the app itself; shows as latency, not as OOM.
- **Mitigate** → raise the limit, fix the leak, set `oom_score_adj` to protect the critical process, add swap only as a buffer.

**Interview one-liners (from the Dec 18 memory mock)**
- **Alert on `MemAvailable` and PSI, never `free`.** `free` dropping toward zero is healthy page cache.
- **Direct reclaim shows as latency, not OOM.** Proof: `pgscan_direct` and `allocstall` in `/proc/vmstat`, `pgscand/s` in `sar -B`, PSI `some` above 0.
- **cgroup order is low < high (throttle) < max (OOM kill).** Judge a cgroup by `memory.stat` `anon`, `memory.events` `oom_kill` and `memory.pressure`, never by `memory.current`.
- **`swappiness=0` doesn't disable swap.** It drops page cache first and swaps anonymous memory only as a last resort.
- **The kernel computes `oom_score`** (RSS + swap + page tables as a share of RAM, 0–1000). **`oom_score_adj`** is the knob you add to it (-1000 to +1000). The killed process may be the victim, not the cause: read the process table in the kernel log above the kill line.
- **Sum PSS, not RSS,** for forked workers (`/proc/<pid>/smaps_rollup`, `smem -t`): copy-on-write pages are shared.
- **Memory PSI with RAM free:** a cgroup at its own `memory.high`/`max`, page-cache refaults (`workingset_refault_file`), compaction (`compact_stall`), or one NUMA node full.

---

## 3. Disk / filesystem

```bash
df -hT                               # bytes used, with filesystem type
df -i                                # inodes used, 100% with free bytes = millions of small files
du -xsh /* 2>/dev/null | sort -h     # where the bytes are (-x = stay on this filesystem)
du -x --max-depth=1 /var | sort -n
find / -xdev -type f -size +1G 2>/dev/null           # big files
find / -xdev -printf '%h\n' 2>/dev/null | sort | uniq -c | sort -rn | head   # inode hogs by dir
lsof +L1                             # deleted-but-open files still holding space
: > /proc/<pid>/fd/<N>               # free that space without restarting (truncate via fd)
iostat -xz 1                         # r_await/w_await (ms), aqu-sz, %util
iotop -oPa                           # which process is doing I/O
pidstat -d 1                         # per-process kB read/written
cat /proc/pressure/io                # PSI: time stalled on I/O
lsblk -f; findmnt; mount | grep ' ro,'   # read-only remount after FS errors?
dmesg -T | grep -iE 'i/o error|ext4|xfs|nvme|blk_update|reset'
smartctl -a /dev/sda                 # disk health
nfsiostat 1; nfsstat -c              # NFS client latency/retransmits
```

**Tells**
- **`df` full, `du` doesn't add up** → (1) deleted files still open (`lsof +L1`), fix with restart or truncate via `/proc/<pid>/fd`; (2) files hidden under a mount point (mounted over a non-empty dir); (3) reserved blocks (ext4 keeps ~5% for root).
- **`df -i` at 100%, bytes free** → inode exhaustion. "No space left on device" with space left. Find the dir with millions of files.
- **`await` high** → the device is slow or queued. **`%util` near 100%** means busy on a single spindle, but is misleading on SSD/NVMe/RAID, which serve requests in parallel. Trust `await` and `aqu-sz` more.
- **Filesystem flipped to `ro`** → kernel hit errors and protected itself. Check `dmesg`.
- **Hung NFS mount** → processes in D state, load climbs, `df` itself hangs. Use `df -l` or `timeout 5 stat /mnt/x`.

---

## 4. Processes

```bash
ps aux --sort=-%cpu | head
ps -eo pid,ppid,user,stat,ni,pcpu,pmem,rss,wchan:32,lstart,cmd --sort=-pcpu | head
pstree -p <pid>; pgrep -a <name>
systemctl status <svc>; systemctl show <svc> -p MainPID,NRestarts,Result
systemctl cat <svc>                  # the unit file actually in effect
cat /proc/<pid>/status               # state, threads, memory, signal masks
cat /proc/<pid>/limits               # Max open files, Max processes
ls /proc/<pid>/fd | wc -l            # FD count, compare to the limit above
cat /proc/sys/fs/file-nr             # system-wide allocated / max FDs
cat /proc/<pid>/wchan; cat /proc/<pid>/stack    # where it's blocked in the kernel (root)
ls -l /proc/<pid>/cwd /proc/<pid>/exe; tr '\0' ' ' < /proc/<pid>/cmdline
prlimit -p <pid>                     # view/change limits on a running process
strace -f -tt -T -p <pid>            # live syscalls with timestamps and durations
strace -c -f -p <pid>                # syscall summary (Ctrl-C after a few seconds)
strace -e trace=network -p <pid>     # only network syscalls
lsof -p <pid>                        # open files and sockets
lsof -i :8080                        # who holds this port
jstack <pid>  |  kill -3 <pid>       # Java thread dump
py-spy dump --pid <pid>              # Python stack dump
echo w > /proc/sysrq-trigger; dmesg -T | tail -50   # dump all D-state tasks' stacks (root)
```

**`STAT` codes:** `R` running · `S` sleeping · `D` uninterruptible (I/O) · `Z` zombie · `T` stopped. Suffixes: `<` high priority, `N` low, `s` session leader, `l` multithreaded, `+` foreground.

**Tells**
- **D state ignores `kill -9`** → the signal is delivered only when the kernel call returns. Find what it waits on (`wchan`, `/proc/<pid>/stack`): usually disk, NFS or a driver. Fix the I/O path, not the process.
- **Zombies** → already dead, waiting for the parent to `wait()`. They only hold a PID. Fix or restart the parent.
- **"Too many open files" (EMFILE)** → FD count hit `Max open files`. Check for a leak (count rising over time, `lsof -p` showing piles of sockets). Your FD-exhaustion story.
- **Can't fork (EAGAIN)** → `ulimit -u`, `/proc/sys/kernel/pid_max`, `threads-max`, or cgroup `pids.max`.
- **`strace -T` shows one call taking seconds** → that is where it hangs (e.g. `connect()`, `read()` on a socket, `fsync()`).

---

## 5. Network

```bash
# Interfaces, routes, neighbors
ip -br a                             # interfaces and addresses, one line each
ip route; ip route get 10.0.0.5      # which interface/gateway/source IP this destination uses
ip neigh                             # ARP table (FAILED/INCOMPLETE = L2 problem)
ip -s link show eth0                 # RX/TX errors and drops
ethtool eth0; ethtool -S eth0        # speed/duplex; NIC-level drop counters

# Sockets
ss -ltnp                             # listeners + owning process
ss -tanp                             # all TCP sockets with state
ss -s                                # summary counts by state
ss -tan state close-wait             # filter by state
ss -tan state time-wait | wc -l
ss -tin dst <ip>                     # per-socket rtt, cwnd, retrans
nstat -az | grep -iE 'retrans|listenoverflow|listendrops|timeout'
netstat -s | grep -iE 'overflow|retrans|reset'
sar -n DEV 1; sar -n TCP,ETCP 1      # throughput; retrans/s

# Reachability and path
ping -c 5 host
mtr -rwc 100 host                    # per-hop loss/latency; where loss starts
traceroute -T -p 443 host            # TCP traceroute (gets through ICMP-blocking firewalls)
nc -vz host 5432                     # TCP port check; -u for UDP

# HTTP and TLS
curl -v https://host/path
curl -sS -o /dev/null -w 'dns:%{time_namelookup} connect:%{time_connect} tls:%{time_appconnect} ttfb:%{time_starttransfer} total:%{time_total} code:%{http_code}\n' https://host/
curl --resolve host:443:10.0.0.5 https://host/   # bypass DNS, hit one specific backend
openssl s_client -connect host:443 -servername host -showcerts </dev/null
openssl s_client -connect host:443 -servername host </dev/null 2>/dev/null | openssl x509 -noout -dates -subject -ext subjectAltName

# DNS
getent ahosts name                   # what the app sees (follows nsswitch: /etc/hosts first)
dig +short name; dig name            # check status: NOERROR / NXDOMAIN / SERVFAIL, and TTL
dig @10.0.0.2 name                   # ask a specific resolver
dig +trace name                      # walk root → TLD → authoritative
dig -x 10.0.0.5                      # reverse (PTR)
cat /etc/resolv.conf; resolvectl status

# Packets
tcpdump -nni eth0 host 10.0.0.5 and port 443
tcpdump -nni any -s0 -c 1000 -w /tmp/cap.pcap port 443        # capture to file
tcpdump -nni eth0 'tcp[tcpflags] & (tcp-syn|tcp-rst) != 0'     # only SYNs and RSTs
tcpdump -nni eth0 'tcp[tcpflags] & tcp-syn != 0 and tcp[tcpflags] & tcp-ack == 0'   # only new connection attempts

# Firewall / conntrack / kernel limits
iptables -L -n -v --line-numbers; iptables -t nat -L -n -v
nft list ruleset
conntrack -C; sysctl net.netfilter.nf_conntrack_max   # table full → "dropping packet" in dmesg
sysctl net.core.somaxconn net.ipv4.tcp_max_syn_backlog net.ipv4.ip_local_port_range
```

**Reading `ss` Recv-Q / Send-Q**
- **LISTEN socket:** Recv-Q = connections waiting in the accept queue; Send-Q = backlog size. Recv-Q near Send-Q = app not calling `accept()` fast enough → listen overflows.
- **ESTAB socket:** Recv-Q > 0 and growing = **your app** isn't reading. Send-Q > 0 and growing = **the peer or network** isn't acknowledging.

**Tells**
- **Connection refused** → an RST came back: host is up, nothing listening, or a firewall REJECT. Fast failure.
- **Connection timeout** → nothing came back: host down, route missing, or a firewall DROP. Slow failure.
- **Stuck in `SYN_SENT` / tcpdump shows SYNs, no SYN-ACK** → SYN isn't arriving or the reply isn't returning: firewall/security group, routing (asymmetric return path), server's SYN backlog full, or the server is down. Capture on both ends.
- **Pile of `CLOSE_WAIT`** → the peer closed; **your app** never called `close()`. App bug (connection leak). Restarting only hides it.
- **Pile of `TIME_WAIT`** → normal on the side that closes first. Only a problem at very high rates of short connections → ephemeral port exhaustion ("Cannot assign requested address"). Fix with connection pooling/keep-alive, not by tweaking kernel settings blindly.
- **Retransmits rising** → loss or congestion on the path. `mtr` to find the hop, `ethtool -S` for NIC drops.
- **`curl -w` timings are cumulative** → slow `dns` = resolver; slow `connect` = network/backlog; slow `tls` = handshake/cert chain; slow `ttfb` minus `tls` = the server itself.
- **`dig` works but the app can't resolve** → the app uses `getent`/nsswitch (`/etc/hosts`, search domains, `ndots`). Test with `getent ahosts`.

---

## 6. Logs

```bash
journalctl -u <svc> --since "1 hour ago"        # one service, recent
journalctl -u <svc> -f -o short-precise         # follow, with microsecond timestamps
journalctl -p err -b                            # errors and worse, this boot
journalctl -k                                   # kernel messages only (= dmesg, persisted)
journalctl --list-boots; journalctl -b -1 -e    # previous boot: why did it reboot/crash?
journalctl _PID=<pid>                           # everything from one process
journalctl --since "2026-12-16 09:00" --until "2026-12-16 09:15"
dmesg -T --level=err,warn; dmesg -wT            # human timestamps; follow
last -x reboot | head; who -b; uptime -s        # when it rebooted
tail -F /var/log/messages                       # -F survives log rotation; -f doesn't
zgrep -c ERROR /var/log/app.log*.gz             # search rotated logs too
ausearch -m avc -ts recent                      # SELinux denials (/var/log/audit/audit.log)
```

**Files:** `/var/log/messages` (RHEL) or `/var/log/syslog` (Debian/Ubuntu) · `/var/log/secure` or `/var/log/auth.log` · `/var/log/audit/audit.log` · app logs under `/var/log/<app>/` · rotation rules in `/etc/logrotate.d/`.

**Log-parsing one-liners (the associative-array accumulator: write these cold)**

```bash
# Status-code counts (combined log format: $9 = status)
awk '{c[$9]++} END {for (k in c) print c[k], k}' access.log | sort -rn

# Top 10 client IPs
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head

# 5xx per minute ($4 = "[16/Dec/2026:07:57:01")
awk '$9 ~ /^5/ {split($4,t,":"); m[t[2]":"t[3]]++} END {for (k in m) print k, m[k]}' access.log | sort

# Average latency and count per endpoint (if the last field is request time)
awk '{s[$7]+=$NF; n[$7]++} END {for (k in s) printf "%s %.3f %d\n", k, s[k]/n[k], n[k]}' access.log | sort -k2 -rn | head

# First and last occurrence of an error
grep -n 'ERROR' app.log | sed -n '1p;$p'
```

**Tells**
- **Start from the incident time and work outward.** Correlate across logs by timestamp: app error → kernel message → deploy/change log.
- **Unexpected restart** → `journalctl -b -1 -e` and `last -x`. Look for OOM, panic, or a watchdog.
- **Service flapping** → `systemctl show -p NRestarts`, then the journal just before each restart.

---

## 7. Containers / Kubernetes (TikTok runs on K8s)

```bash
kubectl get pods -o wide                         # status, restarts, node
kubectl describe pod <pod>                       # Events at the bottom: the "why"
kubectl logs <pod> -c <ctr> --previous           # logs from the crashed container
kubectl get events --sort-by=.lastTimestamp
kubectl top pod; kubectl top node
kubectl get endpoints <svc>                      # empty = selector/readiness mismatch
kubectl rollout status deploy/<d>; kubectl rollout history deploy/<d>; kubectl rollout undo deploy/<d>
kubectl exec -it <pod> -- sh
crictl ps; crictl logs <id>                      # on the node itself
cat /proc/<pid>/cgroup                           # find a process's cgroup
cat /sys/fs/cgroup/<path>/cpu.stat               # nr_throttled, throttled_usec = CPU limit throttling
cat /sys/fs/cgroup/<path>/memory.events          # oom_kill count for the container
nsenter -t <pid> -n ss -tanp                     # run host tools inside the container's network namespace
```

**Tells:** `OOMKilled` / exit 137 = memory limit · `CrashLoopBackOff` = read `--previous` logs · `Pending` = describe → scheduling (resources, taints, PVC) · Service with no endpoints = labels or readiness · rising `nr_throttled` with low average CPU = CPU limit too tight (CFS throttling causes latency, not high CPU).

---

## Gaps filled vs the TikTok prep doc's cheat-sheet

| Area | Prep doc had | Added here |
|---|---|---|
| Method | — | Gregg's 60-second checklist as the opening move |
| CPU | uptime, top, vmstat, mpstat, pidstat | How to read the columns; PSI; `perf record`; `pidstat -w`; `sar` history; steal/softirq tells |
| Memory | free, meminfo, dmesg OOM | `available` vs `free`; slab; direct reclaim (`sar -B`); host vs cgroup OOM; `oom_score_adj` |
| Disk | df, du, iostat, iotop, `lsof \| grep deleted` | `lsof +L1` (faster) and truncate via `/proc/<pid>/fd`; inode-hog finder; `%util` caveat on SSD/NVMe; `ro` remount; NFS hang |
| Process | ps, /proc fd/limits, strace, lsof | `STAT` codes; `strace -c/-T`; `/proc/<pid>/stack`; sysrq `w`; Java/Python stack dumps; fork-failure limits; systemd restart counts |
| Network | ss, ip, ping, mtr, dig, tcpdump, curl, nc, openssl, iptables | Recv-Q/Send-Q meaning; `ss -tin`; `nstat` counters; `ip route get`; `getent ahosts`; inline `curl -w` format (the doc's `@curl-format` needs a file you don't have); `curl --resolve`; TCP traceroute; SYN/RST tcpdump filters; conntrack; ephemeral ports; state tells |
| Logs | journalctl, dmesg, tail | `journalctl -b -1`, `-k`, `-p err`, `_PID=`; `tail -F`; `zgrep`; `ausearch`; awk accumulator one-liners |
| K8s | — | Section 7: kubectl triage, cgroup throttling and OOM files, `nsenter` |

---

## Reading

- **Brendan Gregg, "Linux Performance Analysis in 60,000 Milliseconds"** (Netflix Tech Blog, free). Essential: the source of section 0. https://netflixtechblog.com/linux-performance-analysis-in-60-000-milliseconds-accc10403c55
- **Brendan Gregg, Linux Performance page** (free). Supplementary: the tool-to-subsystem map. https://www.brendangregg.com/linuxperf.html
- **Systems Performance, 2nd ed., Ch. 6 (CPU) and Ch. 7 (Memory)** (paid, already in your notes). Supplementary for this round; essential if they go deep on kernel mechanisms.
- **`man ss`, `man tcpdump` (pcap-filter), `man proc`** (free). Essential for the exact column meanings.
