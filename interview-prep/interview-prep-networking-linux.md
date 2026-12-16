# TikTok USDS — Round 1 Prep Plan: Networking / Linux / Troubleshooting

**Target:** First-round technical screen, week of Jan 5, 2027
**Runway:** ~3 weeks (Dec 16 – Jan 4)
**Format (confirm with recruiter):** likely a live verbal/whiteboard session, possibly a shared terminal for hands-on troubleshooting. Prep for both — be able to *say* the command and *explain what its output tells you*.

---

## Verdict first: where to spend your time

This is your strongest subject — you're not learning it from scratch, you're sharpening recall and delivery. So:

- **Don't over-study** Linux internals and incident response — you live this. Spend that time making answers *crisp and structured out loud*.
- **Shore up these three** (your real gaps for an interview, not for the job):
  1. **Networking depth** — TCP state diagnosis (TIME_WAIT/CLOSE_WAIT), reading `tcpdump` output, and the full DNS resolution chain. Your networking is solid server-side but interviewers push into packet-level detail.
  2. **Verbal structure** — you solve these by instinct; interviewers want to *hear* a method. Practice narrating with a framework (below).
  3. **Your own war stories, tightened** — FD exhaustion, patch automation, Isilon, AD migration. Know the numbers and the one-line "what I'd do differently."

---

## Topic 1 — Linux fundamentals & internals

**Concepts to be fluent in:**
- Boot sequence: BIOS/UEFI → bootloader (GRUB) → kernel → initramfs → `init`/systemd → targets.
- Processes: fork/exec, PID/PPID, process states (R, S, D, Z, T), what **D (uninterruptible sleep)** means and why it's usually I/O, zombies and who reaps them (PID 1), orphans.
- Signals: SIGTERM vs SIGKILL vs SIGHUP, what can't be caught, graceful shutdown.
- Memory: virtual vs resident (VIRT/RES), page cache, swap, what "free" really means (free vs available), the **OOM killer** — when it fires, how it picks a victim (oom_score).
- File descriptors: what they are, per-process and system limits (`ulimit -n`, `/proc/sys/fs/file-max`), what exhaustion looks like.
- Filesystems: inodes (and "disk full but `df` shows space" = inode exhaustion, check `df -i`), hard vs soft links, mount/umount, what holds a deleted-but-open file (`lsof | grep deleted`).
- systemd basics: `systemctl`, units, `journalctl`.
- Bonus (mention, don't over-invest): namespaces + cgroups (you built `capsule` — use it as proof you understand containers from primitives).

**Self-check questions:**
- A process is stuck in D state — what's happening and what do you check?
- `df` says 10% used but writes fail with "No space left" — why? (`df -i`)
- Memory looks "full" in `free` — is that a problem? (page cache)
- How does the OOM killer choose what to kill?

---

## Topic 2 — Linux performance & troubleshooting

**Method: USE** — for each resource (CPU, memory, disk, network) check **U**tilization, **S**aturation, **E**rrors.

**Tool-by-signal map (know what each reveals):**
- Load/CPU: `uptime` (load avg vs core count), `top`/`htop`, `vmstat 1`, `mpstat -P ALL 1`, `pidstat 1`. Key insight: **high load + idle CPU = I/O or D-state processes**, not CPU-bound.
- Memory: `free -h`, `vmstat` (si/so = swapping), `/proc/meminfo`, `dmesg | grep -i oom`.
- Disk I/O: `iostat -xz 1` (%util, await), `iotop`, `df -h`, `df -i`, `du -sh *`.
- Processes: `ps aux --sort=-%cpu`, `ps -eo pid,stat,wchan,cmd`, `/proc/<pid>/` (fd, status, limits, stack).
- Deep dive: `strace -p <pid>` (syscalls — where is it blocked?), `ltrace`, `lsof -p <pid>`, `perf top` (basic).
- Logs: `journalctl -u <svc> --since`, `dmesg -T`, `/var/log/`.

**Scenarios to rehearse:**
- CPU at 100% — one process vs system-wide vs steal time (VM).
- Memory leak vs page cache vs OOM.
- Disk full (bytes vs inodes) and a deleted open file still eating space.
- A process hung — `strace`/`wchan` to find the blocking syscall.

---

## Topic 3 — Networking (your focus area)

**Model & fundamentals:** OSI vs TCP/IP layers; encapsulation; where each tool sits.

**TCP (drill this):**
- 3-way handshake (SYN → SYN-ACK → ACK) and teardown (FIN/ACK, or RST).
- **TCP states** and what they mean operationally: ESTABLISHED, **TIME_WAIT** (normal, on the side that closes first — don't "fix" it blindly), **CLOSE_WAIT** (app not closing sockets — a *bug* signal), SYN_SENT (can't reach/no SYN-ACK).
- **Connection refused vs timeout**: refused = RST = something's there saying no (port closed/firewall reject); timeout = no response (host down, dropped, firewall DROP). Know the difference cold — it's a classic question.
- MTU/fragmentation, Nagle (brief).

**DNS resolution chain (walk it end to end):**
- `/etc/nsswitch.conf` → `/etc/hosts` → `/etc/resolv.conf` → resolver → recursive → root → TLD → authoritative.
- Record types: A, AAAA, CNAME, MX, TXT, NS, PTR (reverse).
- Tools: `dig +trace example.com`, `dig @8.8.8.8 ...`, `nslookup`, `host`. Know TTL and caching.

**TLS (basics):** handshake (ClientHello/ServerHello, cert exchange, key exchange), what a cert verifies, SNI, common failures (expired cert, name mismatch, chain/CA issues). `openssl s_client -connect host:443`.

**The packet walk** (the "what happens when you type a URL" question — your end-to-end story):
DNS resolve → ARP for gateway/host → TCP handshake → TLS handshake → HTTP request → response → render. Be able to name which tool you'd use to observe each step.

**Tool-by-signal map:**
- `ss -tanp` / `ss -s` (sockets + state summary — replaces `netstat`), `netstat -i` (interface errors).
- `ip addr` / `ip route` / `ip neigh` (ARP).
- `ping` (reachability/latency), `traceroute`/`mtr` (path + where loss starts), `mtr` especially for intermittent loss.
- `tcpdump -ni eth0 host X and port Y` — **practice reading the output**: SYN with no SYN-ACK (blocked/no listener), RST (refused), retransmits (loss/latency).
- `curl -v` / `curl -w` (timing breakdown: dns/connect/tls/ttfb), `nc -zv host port` (port open?), `telnet host port`.
- Firewall: `iptables -L -n -v` / `nftables`, reject vs drop.

**Scenarios to rehearse:**
- "Can't reach service X" — reachable? port open? DNS? firewall? app listening (`ss -ltnp`)?
- Intermittent latency/packet loss — `mtr` to find the hop.
- Lots of CLOSE_WAIT — what does it tell you? (app leaking sockets)
- Lots of TIME_WAIT — is it a problem? (usually not)
- DNS resolves wrong/slow — walk the chain.

---

## Topic 4 — Troubleshooting methodology + your stories

**Framework to say out loud (don't skip this — it's what they score):**
1. **Clarify & scope** — what's the symptom, blast radius, since when, what changed?
2. **Observe** — reproduce, check the obvious (logs, monitoring, recent deploys/changes).
3. **Hypothesize** — form a theory from the signals; don't guess-and-restart.
4. **Narrow** — bisect: is it network, host, app, dependency? Test each.
5. **Fix & verify** — resolve, confirm with evidence, watch for recurrence.
6. **Prevent** — postmortem, automation/guardrail so it can't page again.

**Your worked examples (tighten each to ~90 seconds, STAR style):**
- **FD exhaustion** (your flagship): misleading "memory full" alert → traced to file-descriptor exhaustion via `/proc` → restored → built threshold monitor + auto-restart (self-healing) until the app team shipped the code fix. *This hits Linux internals + troubleshooting method + prevention in one story — lead with it.*
- **Patch-cycle automation**: Python/Bash across the full cycle, cut per-server remediation ~90% on the failing 5–10%. (toil → automation)
- **NFS → Dell Isilon migration**: diagnosed/removed I/O bottlenecks, ~70% data-retrieval latency cut. (storage + data path)
- **AD authentication migration, 4,000 servers**: full-lifecycle ownership, change control, zero post-migration outages. (scale + change discipline)

Know your numbers and, for each, one line on **how you measured it** and **what you'd do differently**.

---

## Topic 5 — Distributed systems & observability (light — drift insurance)

Keep this shallow. The round is Linux/networking/troubleshooting; this is so you're not caught flat if the interviewer drifts into the JD's "distributed systems" and "monitoring tools" lines. Speak to it at concept level and be honest it's concept/project depth, not production design.

**Distributed systems — failure modes & mitigations (the useful part for troubleshooting):**
- Core truth: at scale everything is *partial failure* — the network is unreliable, latency is non-zero, nodes die independently.
- Classic failure modes: **cascading failure**, **retry storms** (naive retries amplify an outage), **thundering herd / cache stampede**, head-of-line blocking, **gray failures** (node half-broken, not down).
- Mitigations to name: **timeouts + retries with exponential backoff and jitter**, **idempotency**, **circuit breakers**, **rate limiting / load shedding**, **bulkheads**, **graceful degradation**, health checks + connection draining.
- Load balancing: L4 vs L7, health-check-based removal. Queues (Kafka-style): decoupling + backpressure; watch **consumer lag**.
- Replication/consistency: sync vs async replication, leader/follower, eventual consistency; CAP in one line (under partition, choose consistency or availability). Don't over-claim depth here.
- **Honest framing if pushed:** "I've operated and debugged large-scale systems and seen these failure modes in production; distributed-systems *design* I reason about at concept level and from my own projects."

**Observability (ties to their Prometheus/Grafana/Datadog line):**
- Three pillars: **metrics, logs, traces**. Four golden signals: **latency, traffic, errors, saturation** (USE for resources, RED for services).
- **SLI / SLO / SLA / error budget** — define each crisply: SLI = the measurement, SLO = the target, SLA = the contract, error budget = 1 − SLO.
- Metric types: counter, gauge, **histogram** — and why histograms for latency (percentiles that aggregate across instances).
- Alerting: **symptom-based over cause-based**, **burn-rate alerting**, actionable alerts, alert fatigue.
- Tools: **Prometheus** (pull model, exporters, basic PromQL), **Grafana** (dashboards), **Datadog** (agent-based — be honest you haven't used it in production), **ELK/Kibana** (you built a file-descriptor threshold alert here).
- **Honest framing:** your observability is project-level — you defined SLOs, instrumented the four golden signals with histograms in Prometheus/Grafana on your ML-inference project, and built a Kibana FD alert at work; at Barclays you largely *consumed* dashboards a central team built. Say that plainly; don't claim you built a production observability platform.

---

## Scenario drill bank (practice out loud, with the framework)

1. "A web service is returning intermittent 500s." Walk me through it.
2. "Users report the app is slow." Where do you start?
3. "`ssh` to a host hangs." Diagnose.
4. "Load average is 40 on an 8-core box but CPU is 90% idle." What's going on?
5. "Disk is full but `du` doesn't add up." Explain.
6. "A service can't connect to its database." Connection refused vs timeout — how do each change your path?
7. "DNS for an internal service resolves to the wrong IP." Walk the chain.
8. "After a deploy, latency doubled." What changed, how do you confirm?
9. "`tcpdump` shows SYNs going out but no SYN-ACKs." What does that mean and what's next?
10. "Lots of sockets stuck in CLOSE_WAIT." Diagnose.
11. "A process is in D state and won't die even with SIGKILL." Why, and what do you check?
12. "OOM killer keeps killing our main process." How do you investigate and mitigate?

For each: state the framework, name the exact commands, say what each output would tell you, and end with a prevention step.

---

## Command cheat-sheet (quick reference)

```
# CPU / load
uptime; top; htop; vmstat 1; mpstat -P ALL 1; pidstat 1
# Memory
free -h; cat /proc/meminfo; dmesg -T | grep -i oom
# Disk
df -h; df -i; iostat -xz 1; iotop; du -sh * | sort -h; lsof | grep deleted
# Process
ps aux --sort=-%cpu; ps -eo pid,stat,wchan,cmd; ls -l /proc/<pid>/fd | wc -l; cat /proc/<pid>/limits
strace -p <pid>; lsof -p <pid>
# Network
ss -tanp; ss -s; ss -ltnp; ip addr; ip route; ip neigh
ping host; traceroute host; mtr host
dig +trace name; dig @resolver name; nslookup name
tcpdump -ni eth0 host X and port Y
curl -v https://host; curl -w "@curl-format"; nc -zv host port
openssl s_client -connect host:443
iptables -L -n -v
# Logs
journalctl -u svc --since "1 hour ago"; dmesg -T; tail -f /var/log/messages
```

---

## 3-week schedule (fits the quieter change-freeze period, then back-from-break interview)

**Week A — Dec 16–22 (heaviest; work is lighter during the freeze)**
- Linux internals (Topic 1) + performance/troubleshooting (Topic 2). ~45–60 min/day.
- Write out your 4 war stories in STAR form; time each to ~90 sec.

**Week B — Dec 23–29 (holidays; lighter — keep it alive)**
- Networking (Topic 3), the weak-area focus: TCP states, `tcpdump` reading, DNS chain. ~30 min/day, lighter on the 25th/holidays.
- Read 10 real `tcpdump`/`ss` outputs and interpret them.

**Week C — Dec 30 – Jan 4 (mocks + polish)**
- Run the scenario drill bank out loud, 3–4 per session, with the framework.
- Hit any topic that felt shaky. Re-rehearse war stories.
- Optional: spin up a VM and actually reproduce 2–3 scenarios (FD exhaustion, disk-full-by-inode, a blocked port) so your hands remember the commands.

**Jan 5 → interview day**
- Light only: skim the cheat-sheet, re-read your framework, run your FD story once. No new material. Sleep.

---

## Day-of checklist
- Cheat-sheet open (if allowed) but don't read from it — know it.
- Think out loud; state the framework before diving in.
- For every symptom: "here's what I'd check, here's what that output would tell me."
- If stuck, narrow the surface (network vs host vs app) instead of guessing.
- End answers with a prevention/automation step — that's the SRE signal.
- Have 1–2 questions ready for them (team's on-call model, biggest reliability challenge).
