# dig — Roadmap

> **Status**: Active | **Last Updated**: 2026-12-24 (0.6.0 — cyrius 6.7.24, taar 0.10.0, cmdit 1.5.3)
>
> Milestone path from scaffold (0.1.0) through v1.0 (full BIND `dig` parity + LAN-on-iron + `taar` extraction trigger fired). Per first-party-documentation roadmap shape: **Completed** / **Backlog** / **Future** / **v1.0 criteria**.
>
> Volatile state (binary size, test count, current cycle) lives in [`state.md`](state.md). This file is the milestone plan; state.md is the live snapshot.

---

## Completed

| Version | Landed | Items |
|---|---|---|
| **0.6.0** | 2026-12-24 | **cyrius 6.7.24, taar 0.10.0, cmdit 1.5.3.** Both upstream items of the 0.5.2 audit closed at their source (D7, argv without `/proc`; D8, SIGPIPE from taar's sender). An IPv4 octet with a leading zero is refused. On AGNOS an unanswered TCP connect ends at `+timeout`, and a reset is told from a close. A target without a backend is a build error. CI builds AGNOS and aarch64, runs the aarch64 build, and runs the network cases it had been skipping. |
| **0.5.2** | 2026-11-09 | **P(-1) audit cut.** Five lenses over 0.5.1; 4 P1 / 7 P2 / 18 P3 repaired (a forged TCP fallback reply printed as the answer, a TC=1 failure exiting 0, unknown `+options` accepted silently, argv names echoed raw, TCP without an overall deadline, and more). CLI semantics follow BIND. New `tests/integration/net.sh` (68 checks), stdout buffered, DCE on every build (x86_64 241 → 103 KB). Record: [`../audit/2026-11-08-audit.md`](../audit/2026-11-08-audit.md). |
| **0.1.0** | 2026-05-23 | Initial `cyrius init` scaffold. README + CLAUDE.md + LICENSE + CHANGELOG + cyrius.cyml + tests/dig.{tcyr,bcyr,fcyr} + `.github/workflows/{ci,release}.yml`. Stub `main.cyr` prints `hello from dig`. Stdlib vendored in `lib/` (81 modules incl. `net.cyr`). |
| **0.3.0** | 2026-05-23 | **dig MVP — first end-to-end resolution.** Real UDP queries against arbitrary resolvers; A / AAAA / MX / NS / CNAME / SOA / PTR / TXT / SRV parsed; BIND-shape + `+short` output. 8 src/ modules (cli, dns, ipv4, output, platform/platform_linux, query, resolv) totaling 1410 LOC. 70 test assertions including name-compression cycle detection. Per-backend sovereignty posture: pragmatic POSIX on Linux, AGNOS backend deferred to v1.0 gate (same as yo). At the time, 0.2.x kernel UDP-53 syscall exposure was still pending (the Linux-backend-first bypass kept momentum); that surface has since landed (agnos 1.45.3, #51-54) and the AGNOS backend now resolves end-to-end. |
| **0.4.0** | 2026-08-28 | **EDNS(0) + DNS over TCP.** First feature cut past the MVP line, after the 0.4.x hold lifted. `dig google.com TXT` returns 16 records where it returned none for eight releases. OPT pseudo-RR advertising 1232 (the Flag Day 2020 value, not 4096), `+bufsize` / `+noedns` / `+edns`, extended RCODE folded in so BADVERS stops reading as NOERROR, TCP-53 with RFC 1035 §4.2.2 length framing reached automatically on TC=1 or forced by `+tcp`, and `+dnssec` setting the DO bit. TCP is built on taar's socket primitives — the migration this roadmap parked for "when `+tcp` lands" — which brings the AGNOS arm along without touching the parked backend. Tests 198 → 260. |
| **0.3.8** | 2026-08-28 | **Audit backlog closed** — the 23 P2/P3 findings 0.3.7 left open. Rendering (RFC 5952 AAAA, RFC 3597 unknown types, real CLASS/RCODE names, the doubled FQDN dot), validation (rdata bounded by RDLENGTH not `msg_len`, 13 discarded error returns now reaching the exit code, validate-before-emit), semantics (`dig . NS` works, NXDOMAIN exits 0 like BIND, `@0.0.0.0` no longer exits 2 in silence), resolv.conf (`0.0.0.0` skipped rather than fatal, CRLF, 16 KiB, an audible fallback), the 2x deadline extension from one well-timed packet, and partial answers keeping their footer. Dead code removed. Tests 128 → 198; `tests/dig.fcyr` went from a stub that reported PASS while including no source at all to 1,560,376 assertions across five strategies. |
| **0.3.7** | 2026-08-28 | **P-1 audit / hardening sweep.** Repaired the aarch64 wrong-syscall defect (`platform_linux.cyr` hardcoded an x86_64 table used on every non-AGNOS target), the `+timeout=0` infinite hang, the silently-discarded unknown record type, and a walkable integer-overflow guard. Hardened the reply path: connected UDP socket, RFC 5452 §9.1 question matching, per-attempt query IDs, fail-closed entropy, and junk datagrams no longer consuming retries. Adopted `[deps.cmdit]` 1.2.4 and dropped the never-referenced stdlib `flags`. 70 → 102 assertions, all four repairs mutation-checked. `cyrius audit` green on all four dimensions for the first time. |

---

## Backlog — path to v1.0

Ordered by dependency. Items further down depend on items earlier.

### 0.2.x — Kernel UDP-53 / TCP-53 primitives (kernel-side, in `agnos`) ✅ landed

**Landed**: the agnos r8169 RX-path was solved 2026-05-25 (1.32.7 — RX ring 16→64, iron-validated), and the ring-3 net syscalls dig consumes shipped in the 1.45.x arc. The AGNOS backend (`src/platform_agnos.cyr`) is built and resolves real names end-to-end on agnos (dig 0.3.1 returned an A-record for `example.com` over the UDP syscalls in ring 3 — agnos `net-tool-smoke.sh` 2/2).

- [x] Cyrius-native UDP-53 to userland — **landed agnos 1.45.3 as `udp_bind`#51 / `udp_send`#52 / `udp_recv`#53 / `udp_unbind`#54** (listener-id based, non-blocking; per-query bind/unbind reclaim). `src/platform_agnos.cyr` calls them via the cyrius ≥ 6.2.6 peer (`sys_udp_bind`/`sys_udp_send`/`sys_udp_recv`/`sys_udp_unbind`). Narrow surface, not POSIX socket emulation — per [[project_agnos_kernel_growth_rules]].
- [x] TCP-53 client primitives — **landed agnos 1.45.1 as `sock_connect`#47 / `sock_send`#48 / `sock_recv`#49 / `sock_close`#50**. The kernel surface for DNS-over-TCP exists; wiring dig's `+tcp` path onto it is dig-side 0.4.x work (today `+tcp` is accepted-but-no-op).
- [x] source-port randomization for DNS (RFC 5452) — entropy available (`getrandom`#45, agnos 1.45.0); `src/platform_agnos.cyr` binds a randomized ephemeral source port (49152..65535).
- [x] QEMU smoke — covered by agnos `net-tool-smoke.sh` (a `NET_SELFTEST` execs `/bin/dig @10.0.2.3 example.com` → NOERROR A-record over the udp_bind→send→recv path).

### 0.3.x — dig MVP (basic A-record resolution) ✅ landed 2026-05-23

**Per-backend sovereignty rule** — the Linux backend uses POSIX `socket()` pragmatically, same posture as yo; the AGNOS backend (`src/platform_agnos.cyr`) uses the sovereign UDP-53 syscalls (#51-54) with no POSIX. The 0.2.x kernel-exposure block is cleared (landed agnos 1.45.3).

- [x] `src/main.cyr` argument parsing — hand-rolled in `src/cli.cyr` (the BIND `@server` / `+flag` / positional shape doesn't fit `lib/flags.cyr`'s `--long` grammar). Flags: `+short` / `+noshort`, `+tcp` / `+notcp` (accepted, no-op until 0.4.x), `+timeout=N`, `+retry=N`, `+nodnssec` / `+dnssec` (accepted, no validation yet), `-h` / `--help`.
- [x] DNS query packet construction per RFC 1035 § 4.1 — `src/dns.cyr:dns_build_query`. Random 16-bit query ID via `/dev/urandom`. RD bit set.
- [x] DNS response parsing per RFC 1035 § 4.1 — header (`dns_hdr_*`), question skip (`dns_skip_question`), answer section walk (`dns_answer_section_start` + `dns_parse_rr`). RR types A / NS / CNAME / SOA / PTR / MX / TXT / AAAA / SRV all format end-to-end.
- [x] Name compression decoding (RFC 1035 § 4.1.4) — `dns_decode_name` + `dns_skip_name`. **Cycle-detection guard**: pointers must aim backward + hop budget `NAME_DECODE_MAX_HOPS=32`. Self-pointer, forward-pointer, out-of-bounds-pointer, oversized-label all rejected (verified in `tests/dig.tcyr`).
- [x] Default resolver discovery — `src/resolv.cyr` reads `/etc/resolv.conf`, falls back to `8.8.8.8`. User overrides via `@server`.
- [x] BIND-shape output — `src/output.cyr`. Full header + `;; ->>HEADER<<-` + `;; QUESTION` + `;; ANSWER` + `;; Query time: N ms · server: X · proto: udp` footer. `+short` mode prints bare rdata.

### 0.3.8 — the rest of the 0.3.6 audit ✅ landed 2026-08-28

All 23 remaining P2/P3 findings closed. Rendering (RFC 5952 AAAA, RFC 3597
unknown types, class/RCODE naming, the doubled FQDN dot), validation (rdata
bounded by RDLENGTH, errors propagated to the exit code, MX/SRV/SOA/TXT
validate-before-emit), semantics (root zone queryable, NXDOMAIN exits 0,
`@0.0.0.0` no longer silent), resolv.conf (`0.0.0.0` skipped not fatal, CRLF,
16 KiB buffer, an audible fallback), the 2x deadline extension, and partial
answers keeping their footer. Dead code removed; every `write(2)` routed through
`sys_write`. Tests 128 → 198 and a real fuzz harness at 1,560,376 assertions,
replacing a stub that reported PASS while including no source at all. See
CHANGELOG [0.3.8].

### Upstream — file against cyrius / taar, do not patch locally

Nothing is open.

*Closed at 0.6.0*: taar's TCP sender raised SIGPIPE (audit D8), and since taar
0.9.0 it returns -EPIPE; argv was read from `/proc/self/cmdline` (audit D7), and
since cyrius 6.7.21 and cmdit 1.5.2 it needs no `/proc`.

*Closed at 0.5.2*: the 0.4.0 "stack slot overlapping a parameter" was not a
miscompile but the pre-6.6.18 stdlib `fmt_int_buf` writing 24 bytes into a
16-byte buffer (CYRIUS-2026-0028); and the "no sendto / nanosleep /
clock_gettime wrapper" gap closed at cyrius 6.6.20 — dig now uses
`clock_now_ns`. Both are in [`../audit/2026-11-08-audit.md`](../audit/2026-11-08-audit.md).

---

### AGNOS-arm review — PARKED (user direction 2026-08-28)

**Do not act on this without asking.** The AGNOS backend is still in active
development on the kernel side, so dig's arm is a moving target and re-auditing
it now would review something about to change shape.

What is banked and awaiting that review:

- The 0.3.7 parity fixes (`sys_getrandom` checked at both sites so
  `query.cyr`'s fail-closed entropy contract is actually honoured on this arm;
  peer filtering in `platform_udp_recv` emulating the connect(2) the kernel
  cannot express; `platform_set_recv_timeout_ms` clamped) are **review-verified
  only** — nothing executes this arm, which is how the divergence they close got
  in.
- Open question for the agnos side, filed not fixed: `platform_now_us` is
  `sys_uptime_ms() * 1000`, and `lib/syscalls_x86_64_agnos.cyr` warns that a
  foreground `run` program executes with IF cleared, so the 100 Hz timer never
  fires and #40 is frozen for that program's run. If that holds, `;; Query time:`
  prints 0 unconditionally and — far worse — the recv poll loop and
  `query.cyr`'s deadline loop **never terminate**. The peer already ships
  `sys_uptime_us()` (#95, rdtsc-based, works with interrupts disabled). Unverified
  here: it cannot be checked without executing the arm.
- Executed coverage remains the largest untested surface in the repo.
- **A ready answer to the frozen-clock question** (audit D9, 0.5.2): the stdlib's
  `clock_now_ns` already reads `sys_uptime_us` (#95) on AGNOS, latching to #40
  only where TSC calibration was refused, which is the fix this arm needs. The
  Linux arm moved to it at 0.5.2; `platform_agnos.cyr` was left untouched, per
  the parking.

---

### 0.4.x — Full record-type coverage + advanced flags

- [ ] Additional RR types: HINFO, RRSIG, DNSKEY, DS, NSEC, NSEC3 (the DNSSEC ladder), plus query types beyond the nine `cli.cyr` accepts: ANY, CAA, HTTPS, and RFC 3597 `TYPEnnn` (audit D6). (TXT multi-string and SOA rendering landed at 0.3.x.)
- [ ] `+trace` flag — manual recursion from root servers. Walks root → TLD → authoritative chain, prints each step. Useful for diagnosing delegation issues.
- [~] `+dnssec` flag — **DO bit landed 0.4.0**; dig requests and prints RRSIG/DNSKEY. Chain-of-trust validation against the root KSK (RFC 4034 + RFC 5155) remains. Defer the cryptographic work to a `taar.dnssec` submodule.
- [x] **EDNS(0) support (RFC 6891) — landed 0.4.0.** OPT pseudo-RR, `+bufsize=N`, `+noedns`, extended RCODE folded in (BADVERS was reading as NOERROR without it). Advertises **1232**, not the 4096 this line originally specified — 4096 fragments on most real paths and is a reflection-amplification lever; 1232 is the DNS Flag Day 2020 consensus.
- [x] **TCP fallback on TC=1 (RFC 1035 §4.2.2) — landed 0.4.0.** Automatic on truncation, forced by `+tcp`. Built on taar's socket primitives, which ships both arms — so AGNOS gets TCP without touching the parked backend.
- [ ] IPv6 transport: query via `udp_send` against `2001:4860:4860::8888` (Google) etc.; AAAA queries are already in 0.3.x record-type list.
- [ ] **Retry TCP like UDP** (audit D1): BIND applies `+tries` to TCP; dig makes one TCP attempt.
- [ ] **Fail over across resolv.conf nameservers** (audit D2): only the first usable one is asked; BIND tries each in turn.
- [ ] **`+bufsize=0` sends an OPT with size 0**, as BIND does (audit D3); dig treats it as `+noedns`.
- [ ] **Names round-trip presentation form** (audit D4): `\.` and `\DDD` on input; `;`, `@`, `$`, `(` and `)` escaped on output; `\.` inside a label needs the decoder to keep label boundaries. IDN (BIND converts only on a tty).

### 0.5.x — Iron validation + parity check

**Status**: the r8169 RX-path dependency cleared (solved 2026-05-25, 1.32.7, iron-validated). dig already resolves `example.com` end-to-end on agnos under QEMU (agnos `net-tool-smoke.sh`); the items below are the remaining real-iron (archaemenid) + parity runs.

- [ ] First iron run: `dig example.com` on archaemenid against `192.168.1.1`. Expected: A record returned, query time < 50 ms.
- [ ] First WAN run: `dig @8.8.8.8 google.com`. Expected: A + AAAA, query time in 10-50 ms range from a US residential connection.
- [ ] First DNSSEC run: `dig +dnssec example.com`. Expected: chain validates against the root KSK.
- [ ] Parity benchmark vs BIND's `dig` on the same host — query latency + memory footprint + binary size. Target: ≤ 25 ms median, ≤ 5 MB RSS, ≤ 40 KB binary.
- [ ] **Output layout parity** (audit D5): `;; QUESTION SECTION:` / `;; ANSWER SECTION:`, the `;; flags: ... QUERY: 1, ANSWER: n` line, AUTHORITY and ADDITIONAL sections, BIND's footer (`;; SERVER: X#53(X) (UDP)`), uppercase RFC 3597 hex. Scripts written against BIND parse these.

### 0.6.x — `taar` EXTRACTION (trigger FIRED 2026-06-15, ahead of slot — partially done)

**This is the load-bearing milestone — dig completion is the second-consumer-trigger that shapes the network-probe substrate library.**

- [x] `taar` repo created. Per-protocol submodule layout planned (`icmp`/`dns`/`socket`/`kernel`); **`src/ipv4.cyr` shipped first** (the byte-identical yo/dig codec) → `dist/taar.cyr`. `socket` (UDP + TCP) and `dns` have since folded in — on **whirl's** pull, not dig's. `icmp` and `tls`/`http` remain parked pending a second consumer.
- [ ] Move yo's local ICMP framing + dig's DNS framing into `taar` (`icmp.cyr` / `dns.cyr`) — **still not done, and the premise has shifted**: taar now has its own `dns.cyr`, written for whirl rather than lifted from dig. So this is no longer an extraction dig performs; it is a migration dig would *accept*, trading `src/dns.cyr` for taar's independent implementation. Decide deliberately at 0.4.x, when `+tcp` lands and taar 0.4.0's TC-fallback path becomes the obvious alternative to writing dig's own.
- [x] `yo/cyrius.cyml` + `dig/cyrius.cyml` depend on `taar` (`[deps.taar]` git+path, `modules = ["dist/taar.cyr"]`; the current tag is in [`state.md`](state.md)). CLI surfaces stayed byte-stable.
- [x] yo 0.5.5 + dig 0.3.3 consume `taar` without API change.
- [x] Per [[feedback_dep_lockin_sandhi_unlock]] — extraction fired at the duplication point (2026-06-15), not deferred to dig 1.0. The `ipv4` fold was the moment.
- [x] `whirl` arrived (0.6.13) — but **not in this shape**. It did not add `tcp`/`tls`/`http` submodules to taar: TCP went into taar's existing `socket.cyr`, TLS came from cyrius's stdlib `tls_native`, and HTTP stayed in whirl's own `src/http.cyr`. The prediction that the icmp/dns/socket modules would need no refactor did hold.

---

## Future (post-1.0)

Lower priority. Item shape pinned for orientation; specific versions TBD.

- [ ] **Bulk query mode** (`dig -f queryfile`) — BIND parity for batch DNS-audit workflows.
- [ ] **Reverse-DNS-only shortcut** (`dig -x 192.168.1.1`) — convenience for the PTR lookup.
- [ ] **JSON output** (`dig +json`) — machine-readable, for piping into other tools (`yo --diag`, `aegis`, `phylax` audit chains).
- [ ] **Audit-chain integration** — log to `libro` (released, 2.x) every `dig` invocation + result. Forensic value: *"who queried what, when, with what outcome."*
- [ ] **DNS-over-HTTPS (DoH) / DNS-over-TLS (DoT)** — RFC 8484 / RFC 7858. Waits on `taar.http` + `taar.tls`, which taar adds when a second consumer needs them; whirl ships HTTPS from its own tree and the stdlib's TLS, not from taar.
- [ ] **DNSSEC trust-anchor management** — manage the local trust-anchor file (root KSK rollover); separate sub-command (`dig trust-anchor refresh`).

---

## v1.0 criteria (release gate)

### 0.7.x — Host-target parity (the `platform.cyr` deferral, pulled in)

**Pulled onto the roadmap 2026-08-28**, out of "Out of scope". `src/platform.cyr` had carried a bare `Windows / macOS branches still TODO` since the 2026-06-14 AGNOS breakout, with the roadmap simultaneously declaring those targets excluded — the code said "planned", the plan said "no". The code was right: the stdlib has since grown the macOS and Windows peers dig was waiting on, so the reason for the exclusion has expired.

The 0.3.6 audit found the deferral was not merely a missing feature: **dig's build succeeded on targets it could not actually run**, which was the more urgent half. Both cases are closed, the first two items here:

- [x] **`--aarch64` produced a wrong binary and reported OK — FIXED in 0.3.7.** `src/platform_linux.cyr` hardcoded an x86_64 syscall table (`_LX_SYS_*`) while `platform.cyr` selected the Linux backend for *every* non-AGNOS target (it did so through 0.5.2). On aarch64 those numbers mean unrelated calls — `read` 0 is `io_setup`, `close` 3 is `io_submit`, `sendto` 44 is `fstatfs`, and `nanosleep` **35 is `unlinkat`**, which the retry backoff invoked on every retry. Verified rather than reasoned: the 0.3.6 aarch64 build answers "no servers could be reached" under `qemu-aarch64`; the 0.3.7 build resolves.

  Repaired by moving to the stdlib's arch-dispatched wrappers. **One correction to the original diagnosis**, worth recording because it shaped the fix: `SYS_SENDTO` / `SYS_NANOSLEEP` / `SYS_CLOCK_GETTIME` do **not** exist as per-arch constants — the stdlib names none of the three, on either arch. `sendto` was avoided entirely by switching to connect-then-write (taar's pattern, which also closes an off-path spoofing hole); `clock_gettime` and `nanosleep` stayed arch-guarded literals in dig at 0.3.7. That stdlib gap is closed: dig's last literal left at 0.5.2 for `clock_now_ns`, and since cyrius 6.7.22 the `syscalls` module has `sys_clock_monotonic_ns` on every target.
- [x] **`--win` said OK over a binary that could not open a socket: refused since 0.6.0.** `src/platform.cyr` stops the build for any target that is neither Linux nor AGNOS, and CI checks it.
- [ ] `src/platform_windows.cyr` and `src/platform_macos.cyr` — the nine-function `platform_*` surface. The stdlib no longer blocks the UDP half: `lib/net.cyr` has `udp_socket` / `sock_sendto` / `sock_recv` on both (Winsock on Windows; at cyrius 6.7.24 the `sys_socket` family itself still answers -ENOSYS there, and `lib/syscalls_macos.cyr` does not have it). *Waits on:* taar, whose TCP has a POSIX and an AGNOS arm only, and dig's TC=1 fallback needs it; `sys_openat` on Windows, which taar's resolver references; and hosts to run the result on.
- [x] **CI builds every target dig claims (0.6.0):** AGNOS and aarch64 beside the host, with the unit suite and the network cases run on the aarch64 build under qemu-user. The AGNOS build is compiled only; its run is agnos's `net-tool-smoke.sh`.
- [ ] Only once a target builds *and* runs should it be claimed in README (its *Build* section lists Linux x86_64, Linux aarch64 and AGNOS).

**Sequencing note**: the aarch64 repair went into 0.3.7 because it was a live wrong-syscall bug on a target the toolchain built without complaint. The macOS and Windows backends are genuine ports and stay here.

---

Ship 1.0 when all of these are true. Pre-1.0 minor cycles can land partial subsets; the v1.0 tag is the all-of-these gate.

- [ ] **Feature parity with BIND `dig`**: A / AAAA / MX / TXT / NS / CNAME / SOA / SRV / PTR / DNSKEY / RRSIG / DS / NSEC / NSEC3, `+short` / `+trace` / `+tcp` / `+dnssec` / `+timeout` / `+retry`, IPv4 + IPv6 transport, EDNS(0).
- [ ] **`taar` extracted** as a separate repo — STARTED (`dig` depends on it via `[deps.taar]` for the `ipv4` codec, lifted out of dig, and the TCP primitives). Remaining for v1.0: dig's `dns`/UDP primitives also live in `taar` rather than locally — see the 0.6.x note above on why this is now a migration decision rather than an extraction.
- [ ] **LAN-on-iron validated** on archaemenid against the home gateway resolver (`192.168.1.1`) and at least one public resolver (`8.8.8.8`, `1.1.1.1`).
- [x] **QEMU validated** via agnos's `scripts/smoke/net-tool-smoke.sh` — boots a kernel with dig on its ext2 root filesystem and queries SLIRP's built-in DNS at `10.0.2.3` for `example.com`. The script checks that dig was started and that it finished; it prints the answer but does not check it, so read it in the output. dig 0.6.0 on agnos 1.58.2: 2/2, NOERROR with two A-records. (This criterion named a `scripts/qemu-smoke.sh` that has never existed in this repo; the gate lives in agnos. Corrected 0.3.7, and at 0.6.0 for the script's path and for what it checks.)
- [ ] **No POSIX `socket()`** on the **AGNOS backend** of `dig` or `taar` — already true for both, and re-verified at 0.3.7. The blanket "anywhere in dig or taar" reading was never the actual rule: `src/platform_linux.cyr` is the deliberate pragmatic-POSIX arm and the per-backend posture is what CLAUDE.md and state.md have always said. What v1.0 gates is that the AGNOS arm stays sovereign. Sovereign kernel primitives only, there. Audit pass per [first-party-standards § Security Hardening](https://github.com/MacCracken/agnosticos/blob/main/docs/development/first-party/first-party-standards.md#security-hardening-required-before-every-release).
- [ ] **Tests**: `tests/dig.tcyr` via `cyrius test` — the ≥ 40-assertion floor is long cleared (**414** at 0.6.0), and every record type dig formats, the RFC 3597 hex form, and EDNS(0) in queries and replies have tests. The DNSSEC types still print as hex; their formatting brings its own tests. (This criterion named a `scripts/test.sh` that has never existed; corrected 0.3.7.) `tests/dig.fcyr` fuzzes the response-frame parser (the security-critical path — DNS responses are the classic supply-chain compromise vector). Open: a benchmark vs BIND's `dig`; `tests/dig.bcyr` times dig's own functions only.
- [ ] **Docs**: ADR for the resolver-discovery decision (`/etc/resolv.conf` vs hardcoded fallback vs runtime config) — the material now exists and is scattered across `src/platform_agnos.cyr`'s header and three CHANGELOG entries (0.3.5 kernel-leased preference, 0.3.6 wrapper move, 0.3.7 hardening); it needs writing down, not deciding. Architecture note for the name-compression cycle-detection invariant **and** the RFC 5452 reply-acceptance chain added at 0.3.7 (ID + QR + question + connected socket — four checks whose interaction is the actual security property). Guide for the DNSSEC trust-anchor workflow. `docs/adr/` and `docs/architecture/` are both still empty placeholders.
- [ ] **CI green**: `.github/workflows/{ci,release}.yml` both green on the v1.0 candidate commit. Release workflow auto-uploads `build/dig` to the GitHub release.
- [x] **CI builds every target dig claims** (0.6.0). See § 0.7.x.

---

## Out of scope (for v1.0)

Deliberate exclusions — keeps future contributors from adding to v1.0 by accident.

- **Authoritative-server mode** — `dig` is a resolver client, not a server. The AGNOS authoritative-DNS-server, if/when it lands, will be a separate repo with its own naming-lane decision.
- **Caching resolver mode** — same lane separation. dig is one-shot query-and-print; the local-caching-resolver concern (Unbound-equivalent) is separate.
- **GUI / TUI front-end** — dig is CLI-only.

---

## Cross-references

- **Substrate (extracted via dig)**: [taar — scaffolded 2026-06-15; dig consumes its ipv4 codec and TCP primitives](https://github.com/MacCracken/agnosticos/blob/main/docs/development/planning/shared-crates.md).
- **Sibling tools**: [yo — consumes taar](https://github.com/MacCracken/yo), [whirl — the third taar consumer](https://github.com/MacCracken/agnosticos/blob/main/docs/development/planning/shared-crates.md).
- **Iron dependency**: [agnos r8169 RX-path 5-part bundle](https://github.com/MacCracken/agnosticos/blob/main/docs/development/r8169-rx-path-audit.md) — **cleared** (r8169 RX solved 2026-05-25, 1.32.7, iron-validated). The LAN-on-iron path is unblocked; what remains is the actual archaemenid dig run.
- **Kernel-growth posture**: AGNOS `state.md` + memory [[project_agnos_kernel_growth_rules]].
- **Naming lane**: English-wordplay / trickster lane (cultural-reference path: Cyrus from The Warriors → Cyrius the language) per [[feedback_naming_lanes]] memory. Family: cmdrs, bnrmr, iam, hapi, kii, yo, **dig**, whirl.
