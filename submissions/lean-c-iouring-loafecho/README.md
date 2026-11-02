# lean-c-iouring-loafecho

| | |
|---|---|
| Language | C (gnu11), gcc 13.3 |
| I/O | io_uring via liburing 2.5 (Linux 6.8), no framework |
| SQLite | 3.54.1 amalgamation compiled into the binary (stock, unpatched; build.sh downloads it pinned by SHA-256) |
| Nginx | **No: direct on `0.0.0.0:80`** |
| Spec | Lean 4 (v4.35.0) in `spec/` |

## Layout

- `src/server.c` — HTTP/1.1 server, routing, auth, request validation, group commit.
- `src/sha256.h`, `src/jwt.h`, `src/json.h` — SHA-256/HMAC, HS256 JWT verification, a strict JSON validator. Hand-written, no libraries.
- `src/db.c`, `src/db.h` — the SQLite layer (one translation unit with `deps/sqlite3.c`).
- `spec/` — the Lean 4 model and proofs.

## What is proved, and what is only tested

`spec/` models the tables and proves that two cheap read plans give the same answer as the reference SQL in SPEC.md,
as long as an invariant **Inv** holds. Inv: post ids are dense `1..n`, `created_at` never decreases as the id grows, and
every post's author exists.

- `feed_eq_tail`: under Inv, "20 newest by `(created_at DESC, id DESC)`" is the last 20 rows reversed.
- `feedPlan_eq`, `postPlan_eq`: the B-tree walk plans equal the reference feed and post lookups.
- `checkInv_sound`: the executable check implies Inv.
- `inv_addPost`: an insert that passes `insertOk` (new id = old max + 1, `created_at` ≥ the last one, author exists) keeps Inv.

The C code mirrors those plans: `checkInv` runs once at open, `insertOk` after every insert, and `PRAGMA data_version`
is checked at the start of every batch, so a write by another process is noticed. Any failure switches the connection
to `plan=sql` (the reference SQL) for the rest of its life. The server prints the plan line (`invariant=ok plan=btree`)
at startup and again if it changes. The C is **tested, not proved**: the 42 checks in `test/test.sh`, plus
`bin/server --selfcheck <db>`, which serves the feed, posts 1, 250000, 500000 and 10,000 random ids with both plans and
compares the bytes (it exits 0 only with zero mismatches).

Build and check the spec (on a dev box with elan; build.sh does not touch it):

```bash
cd spec && lake build && lake env lean Spec/Axioms.lean
```

## Optimizations and why

- **One request thread; one io_uring per 65,535 connections, up to six.** The box has one vCPU, so threads would only
  add context switches and locking. Every ring uses `SINGLE_ISSUER | DEFER_TASKRUN | COOP_TASKRUN | TASKRUN_FLAG`, so
  completions are handled in batches with no interrupts in between. A ring's fixed-file table can't be larger than
  `RLIMIT_NOFILE`, which the grader's unit sets to 65,535. The first version of this server had one ring and was scored
  at 65,000 users at 28 % CPU: the kernel accepted every connection past the table and then reset it. The thread now
  drives up to six rings: ring 0 at startup, and ring k+1, created between batches, the first time no existing ring has
  room. Below one full table there is exactly one ring and the loop is the same as before: one
  `io_uring_submit_and_wait` per batch. With several rings, the loop enters only the rings that have something to
  submit or deferred work the kernel has flagged (`IORING_SQ_TASKRUN`). When no ring has completions it sleeps in
  `epoll_wait` on one eventfd per ring. The eventfds are switched off (`IORING_CQ_EVENTFD_DISABLED`) except around that
  sleep, and after switching them on the loop checks every ring once more, so a completion can't fall between the
  check and the sleep. A 1-second timeout backs this up and counts every wakeup it had to rescue (`lost_wakeups=` in
  the line the server prints on SIGUSR1 and on shutdown); the count was 0 in every test below. Completions from all
  rings form one batch: one transaction, one commit, and nothing is sent before the commit.
- **Direct descriptors, bounded accepts, multishot recv, provided buffers.** Accepted sockets go straight into a ring's
  fixed-file table, so there is no fd per connection and no per-request file lookup. Every k6 user holds one
  connection, so each table is as large as `RLIMIT_NOFILE` allows (at most 65,536). The port has eight `SO_REUSEPORT`
  listeners (`somaxconn` is left alone, so each has a 4,096 backlog). Each listener keeps 32 one-shot `accept_direct`
  requests in flight, each on the lowest ring that still has room: slots taken + accepts in flight + 16 ≤ table size.
  A slot counts as taken from its accept completion until its `close_direct` completes. So the kernel is never asked to
  accept into a full table; a multishot accept would be, and would then drop the connection (ENFILE). With all six
  rings full (393,114 connections at the grader's limit), new connections wait in the listen backlogs, unaccepted,
  until slots are freed. Before opening the listeners the server binds the port once without `SO_REUSEPORT`, so a
  stale server still holding the port makes startup fail instead of silently sharing it. Each connection has one
  multishot recv, re-armed only when the kernel ends it. Data lands in a ring of 4096 × 2 KB buffers per io_uring
  instead of a buffer per connection. Memory per idle keep-alive connection, measured as the service cgroup's
  `memory.current` growth at 20,000 held connections after one GET /feed each: 1.64 KB, of which 1.53 KB is the
  kernel's own per-socket objects (socket inode, file, dentry, the armed recv request) and 0.11 KB is the
  connection's slot in user space; nothing else is held while idle (see "Hand-rolled HTTP and JSON" below). Each
  extra ring adds its own 8 MB of receive buffers, its SQ and CQ, and its table. Ubuntu's 6.8 kernel
  rejects a normal buffer-ring registration with EINVAL (Launchpad #2162843; the reserved-field check is inverted).
  The server retries once with the reserved field set, and if that also fails it falls back to a 2 KB buffer per
  connection and plain recv, ring by ring. The log says which path it took. Idle connections are never timed out.
- **Group commit.** Every batch of completions runs between `db_batch_begin` and `db_batch_commit`. All writes in a batch
  share one `BEGIN IMMEDIATE … COMMIT` (WAL, `synchronous=NORMAL`). No response is handed to the kernel until the
  commit returns, so a 201 always means the row is committed. If the commit fails, every write response in that batch
  becomes a 500. WAL checkpoints run between batches (`wal_autocheckpoint=0`, passive checkpoint past 1000 frames).
- **B-tree read plans.** The feed is 20 rows walked back from the end of the `posts` B-tree, and a post is a rowid seek.
  Each plan adds an author rowid lookup and a like count from `likes_post_id_idx` (the feed counts all 20 in one index range walk). That avoids sorting 500k rows by
  `created_at`. The plans are correct under Inv (proved above), and the server falls back to SQL whenever Inv can't be
  shown.
- **JWT: the HMAC pads are computed once.** The SHA-256 states after `key⊕ipad` and `key⊕opad` are built at startup, so
  verifying a token costs two short SHA-256 runs. Every token is still verified in full, every time (no caching).
- **Hand-rolled HTTP and JSON.** Requests are parsed in place from the receive buffer. Pipelined requests and requests
  split across reads are handled, and `Expect: 100-continue` is answered. Bodies are checked by a strict RFC 8259
  validator that decodes `\uXXXX` and surrogate pairs. Responses are written straight into the connection's send buffer
  with an exact `Content-Length`. That buffer is allocated per response (one malloc) and freed when its send completes,
  and a partial request's buffer is freed once the request is complete, so an idle keep-alive connection holds no heap
  beyond its 112-byte slot.
- No response caches, no table copies in memory: every request reads SQLite through its own 256 MiB page cache (`cache_size=-262144`, `mmap_size=0`), so hot B-tree pages keep their parsed headers between fetches.
- **A pass-through wrapper around SQLite's own page cache** (public `SQLITE_CONFIG_PCACHE2`; it forwards everything and stores no data itself) skips a COMMIT's page-cache truncate when its per-cache bitmap of page numbers shows nothing to drop: after a B-tree split moves a page through page number 262,145, the built-in cache otherwise walks its whole hash table on every COMMIT to drop nothing (`dbtest --pcache` tests it).

## Connections past one table: how it was tested

On a 10-vCPU dev VM (kernel 6.8.0, loopback, so these check behaviour and relative cost, not the grader's numbers).
`kill -USR1` makes the server print a counters line (rings, slots taken per ring, accepts, accept errors, ENFILE,
epoll sleeps, lost wakeups); it prints the same line on SIGTERM before it exits.

- **150,000 connections at the grader's limit** (`prlimit --nofile=65535`, clients on 11 loopback source addresses):
  three rings (65,519 + 65,519 + 18,962 connections). Every connection got a GET /feed answered when it opened and
  another one two minutes later: 300,000 of 300,000, no resets or EOFs at the client, no accept errors, no ENFILE,
  no lost wakeups, no listen overflows.
- **Small tables** (`prlimit --nofile=512`, so six rings of 512 slots, 496 usable): 2,900 connections fill six rings.
  400 more: 76 are accepted and answered, and the other 324 wait unaccepted in the listen backlogs (no resets). After
  1,000 of the first connections close, all 324 are accepted into the freed slots and answered.
- The 42 checks of `test/test.sh` pass with six 64-slot rings (`prlimit --nofile=64`) and with 600 held connections on
  256-slot rings, where the checks are served on rings 1–3.
- **Wakeups**: 200 ping-pong clients spread over six 64-slot rings. With 0–3 ms pauses for 10 minutes (29 M requests,
  server saturated) and with 0–30 ms pauses for 2 minutes (450,000–520,000 epoll sleeps per run), no lost wakeups. At
  the lighter load the mean latency was 0.11–0.13 ms and at least 99.8 % of requests took under 3.2 ms, in the same
  range as one ring (0.10–0.13 ms) and the previous build (0.11–0.19 ms). The slowest single requests took 8–41 ms
  across all three builds (128 ms once, in a six-ring run while another benchmark was loading the same machine). In the
  run where they were logged (six rings, slowest 21 ms), all six requests over 20 ms had been sent in the same
  millisecond on six different connections, which looks like one stall of the loop or the machine; the lost-wakeup
  counter stayed 0.
- **CPU per request with one ring**: saturating GET /feed from 200 connections, server pinned to one core, builds
  run in rotated order: 24.2 µs per request for the previous build and 23.6 µs for this one, which is within the noise.
  (On loopback the client's TCP receive work is billed to the server too, so only the ratio means anything.)

## Scripts

- `install.sh` (root): apt installs gcc-13 `13.3.0-6ubuntu2~24.04.1`, liburing-dev `2.5-1build1`, make, curl and
  ca-certificates. If those exact versions have left the archive, it installs whatever noble currently ships.
- `build.sh`: downloads and verifies the amalgamation if `deps/` doesn't already have it, then compiles `src/db.c` and
  `src/server.c` and links `bin/server`. C only.
- PGO (default; `PGO=0` skips it): `build.sh` builds an instrumented binary, runs `bin/server --pgo-train` (in-process, no network or seed: a small temp DB built from the schema, ~70k raw HTTP requests in the load.js mix through the real parser, handlers and batches, 35k JWT checks; the DB is deleted after), then rebuilds with `-fprofile-use`.
- `start.sh`: `exec ./bin/server` in the foreground. Env: `SQLITE_PATH`, `JWT_SECRET`, `HOST` (default `0.0.0.0`), `PORT`
  (default `80`).
