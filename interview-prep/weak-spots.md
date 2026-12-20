# Weak spots

Gaps found in drills and mocks, and when to re-test each one. The prep plan's weak-spot slot works from this file.

## How to use it

- **Re-test cold.** Answer out loud or on paper before looking anything up. Then check against the drill page (search the term in the **Drill** column) or your notes.
- **Rhythm:** R1 is 2 days after the gap was found, R2 is 7 days after R1 passes. A gap is **closed** after two full answers in a row.
- **Status values:** `open` → `r1-pass` → `closed`. A miss at R1 or R2 resets the status to `open`, with a new R1 date 2 days later.
- **Adding a gap:** copy the template row at the bottom into the right section, and give it the next ID for that section.
- **When a gap closes:** move its row to **Closed**, with the date.

## Answer checklist (use on every question)

1. **Count the parts** of the question before speaking, and answer each one.
2. **Mechanism:** what the kernel or app is actually doing.
3. **Evidence:** the exact command, file and field ("`pgscan_direct` in `/proc/vmstat`", not "check vmstat").
4. **Fix and prevent.**
5. **Never skip.** A partial answer scores; silence doesn't.

## Processes & signals (found 2026-12-18, processes quiz: 0/10)

| ID | Gap | Drill | R1 | R2 | Status |
|---|---|---|---|---|---|
| P1 | Fork → exec → wait → reap for a shell command | Drill: `what happens at the process`; `strace -f` demo | 2026-12-20 | | open |
| P2 | Zombie: why the kernel keeps it, why `kill -9` fails, reaping via the parent | Drill: `zombie`; zombie.py demo | 2026-12-20 | | open |
| P3 | Find the parent behind thousands of zombies (awk one-liner) | Drill: `defunct` | 2026-12-20 | | open |
| P4 | PID 1 in a container: zombies pile up, SIGTERM ignored, tini | Drill: `tini` | 2026-12-20 | | open |
| P5 | Signal numbers and which can't be caught (HUP 1, KILL 9, TERM 15, STOP 19) | Drill: `uncatchable` | 2026-12-20 | | open |
| P6 | SSH drops: SIGHUP to jobs; nohup, setsid, tmux, `disown -h` | Drill: `SIGHUP`, `disown` | 2026-12-20 | | open |
| P7 | Read signal masks: SigBlk, SigIgn, SigCgt bitmasks | Drill: `SigCgt` | 2026-12-20 | | open |
| P8 | SIGTERM caught but process not exiting: causes, plus strace, wchan, py-spy | Drill: `hasn't exited` | 2026-12-20 | | open |
| P9 | fork copy-on-write; Redis BGSAVE memory and overcommit | Drill: `BGSAVE` | 2026-12-20 | | open |

## Memory (found 2026-12-18, memory mock: 0 correct, 4 partly, 4 wrong)

| ID | Gap | Drill | R1 | R2 | Status |
|---|---|---|---|---|---|
| M1 | Alert on MemAvailable or PSI, never `free`; say why | Drill: `free -h`; cheat-sheet §2 | 2026-12-20 | | open |
| M2 | Forked workers: PSS vs RSS, where to read (`smaps_rollup`, `smem`) | Drill: `PSS` | 2026-12-20 | | open |
| M3 | Direct reclaim evidence: `pgscan_direct`, `allocstall`, `sar -B`, PSI | Drill: `direct reclaim` | 2026-12-20 | | open |
| M4 | swappiness: drops cache first, doesn't disable swap; swap-off trade-offs | Drill: `swappiness` | 2026-12-20 | | open |
| M5 | oom_score (kernel) vs oom_score_adj (knob); victim vs cause; protecting a process | Drill: `oom_score` | 2026-12-20 | | open |
| M6 | Pod OOM with low `kubectl top`: anon vs file, `memory.stat`/`events`/`peak` | Drill: `memory.current` | 2026-12-20 | | open |
| M7 | cgroup order low < high < max; alert on `memory.pressure` | Lab: memlab rerun with `memory.high` | 2026-12-20 | | open |
| M8 | Memory PSI with free RAM: cgroup limits, refaults, compaction, NUMA | Drill: `PSI` | 2026-12-20 | | open |

## Storage (found 2026-12-19, storage drill: stopped at 5/10, 3 partly, 2 skipped)

| ID | Gap | Drill | R1 | R2 | Status |
|---|---|---|---|---|---|
| S1 | An inode doesn't hold the name; same-filesystem `mv` = `rename()`, inode untouched | Drill: `inode` | 2026-12-21 | | open |
| S2 | Why no hard links to directories (cycles; breaks `..`, find, du, fsck) | Drill: `hard link` | 2026-12-21 | | open |
| S3 | Reclaim deleted-but-open space without a restart: truncate via `/proc/<pid>/fd` | Drill: `deleted` | 2026-12-21 | | open |
| S4 | ext4 journal: protects metadata consistency, not un-fsynced data; ordered/writeback/journal | Teach + lab (not yet done) | 2026-12-21 | | open |
| S5 | Crash-safe write: temp file, fsync, rename, fsync dir; zero-length file trap | Teach + lab (not yet done) | 2026-12-21 | | open |
| S6 | Check journal, mode and state: `tune2fs -l`, `/proc/fs/ext4/*/options` | Lab on your WSL root disk | 2026-12-21 | | open |

## Scripting

| ID | Gap | Drill | R1 | R2 | Status |
|---|---|---|---|---|---|
| X1 | awk associative-array accumulator, written cold under time pressure | Drill: Text & scripting cards on the practice access.log | 2026-12-21 | | open |

## Answer technique (checked in every mock, not re-tested on dates)

| ID | Gap | Seen in | Status |
|---|---|---|---|
| T1 | Answers only the first part of a multi-part question | Memory Q1, Q3, Q5; storage Q1, Q2 | open |
| T2 | Vague evidence ("check /proc/vmstat") instead of exact file and field | Memory Q3 | open |
| T3 | Skips instead of a partial answer | Processes Q4, Q6, Q7, Q9, Q10; memory Q6, Q7; storage Q4, Q5 | open |

## Closed

| ID | Gap | Closed on |
|---|---|---|

## Template row

```
| X2 | <gap in one line> | Drill: `<search term>` | <found + 2 days> | | open |
```

## 2026-12-20: WSL readiness lab quiz
- [ ] What iptables -L -n hides (-v/-S, raw/mangle/nat tables, native nft, legacy split, ip6tables); timeout vs refused (DROP vs RST/REJECT); tcpdump to locate the drop. STUDY first, re-test Dec 22
- [ ] iostat: first report = since boot; read r_await/w_await + aqu-sz from iostat -xz 1 5; %util is misleading on SSD/NVMe; %iowait is idle time, use PSI /proc/pressure/io. STUDY first, re-test Dec 22
- [ ] FD limits: connections ≠ fds (JARs, CLOSE_WAIT); fix = systemctl edit → LimitNOFILE= then verify /proc/PID/limits; ENFILE vs EMFILE. Re-test Dec 22
- [ ] ENOSPC causes besides inodes: wrong mount checked, thin pool, XFS project quota (user quota = EDQUOT, not ENOSPC). Re-test Dec 22
- [ ] VM NAT checks: ip_forward, nat LIBVIRT_PRT MASQUERADE, FORWARD chains / Docker policy DROP; fix = virsh net-destroy/net-start default. Re-test before Dec 27
