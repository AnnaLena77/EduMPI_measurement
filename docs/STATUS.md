# Status: what is done and what was tested

Last updated 2026-12-25. This page records only what was actually built and run. The design
and the full plan are in `EDUMPI_T_DEVELOPMENT_PLAN.md` (kept next to this repository).

## 1. Overview

| Part | State |
|---|---|
| Open MPI fork `FuldaHPC/code-ompi_edumpi_t` (base: upstream `main`, 6.1.0a1, commit `89b41f785f`) | builds (release and debug); WP-A on branch `mpit/pml-common-events` and WP-B on branch `mpit/coll-events` (stacked on WP-A), both implemented, pushed to the fork and tested |
| This tool (`EduMPI_measurement`) | milestones G1 (store, file sink), G2 (70 PMPI wrappers), G3 (MPI_T backend: completion, internal sums, bitmaps, algorithms) G4 (late sender/receiver on ob1) and G1b (PostgreSQL sink) done; G5, G6 open |
| Upstream pull requests | none (decision: prototype first) |

## 2. Test environment

FuldaHPC cluster (NixOS, Slurm partition `vip`), nodes `compute-00`/`compute-01`, system
Open MPI 5.0.9 and UCX 1.19.0 (UCX built without statistics). The fork is built with
internal PMIx/hwloc/PRRTE, `--disable-mpi-fortran`; release (`main-rel`) and
`--enable-debug` (`main-dbg`, `dev-dbg`). Builds run on node-local `/tmp` (one-off) or in a
persistent tree on `/data` (development); results are in `/data/fdai0231/edumpi-t/`. The job
scripts are in `cluster/`.

## 3. Results

### 3.1 Upstream baseline (WP-0)

| Check | Result | Job / script |
|---|---|---|
| Release build of upstream `main` | OK, 40 min; 27 MPI_T events, 18 of them `ompi.pml_ob1_*` | 10351, `cluster/build.sbatch` |
| Debug build and `ompi/test/t` | OK, 25/25 pass | 10361, `cluster/build_check.sbatch` |
| `test/util` (includes the event engine test `mca_base_event_test`) | 33/33 pass | 10372, `cluster/util_check.sbatch` |
| Existing ob1 events, 2 ranks, probe `tests/mpit_ob1_probe.c` | see 3.2 | 10357 (tcp, 2 nodes), 10360 (sm, 1 node), 10359 (ucx) |

### 3.2 What the existing ob1 events show (measured, one-second delay)

- **Late sender** works with existing events: `request_activate` to `posted_match` of the same
  request token = 1000.47 ms.
- **Late receiver, receiver side:** `unexpected_insert` to `unexpected_match` (same fragment
  token) = 1000.18 ms.
- **Late receiver, sender side (rendezvous, 4 MiB):** `request_activate` to the first
  `transfer` event = 1000.39 ms (`transfer_begin` fires immediately).
- Eager and rendezvous differ in the event pattern. Internal messages of collectives are
  recognisable by negative tags (barrier = −16).
- **Gap found:** the request events carry no peer and tag; over `btl tcp` a send's peer and tag
  appear in no event. Under `pml ucx` no ob1 event is raised at all. This is what WP-A closes.
- Event timestamps are per process; only differences between events of the same rank are valid.

### 3.3 WP-A: PML independent point-to-point events (branch `mpit/pml-common-events`)

Four events, bound to a communicator, source `ompi`, level 4:

| Event | Payload |
|---|---|
| `ompi.pml_send_start`, `ompi.pml_recv_start` | request (u64 token), parent (u64, reserved 0), length (i64), peer (i32, `MPI_ANY_SOURCE` possible), peer_world (i32), tag (i32, negative = internal collective message), flags (i32: 1 sync, 2 ready, 4 buffered, 8 blocking, 16 persistent) |
| `ompi.pml_send_complete`, `ompi.pml_recv_complete` | request, length (bytes transferred), peer (real source for a receive), peer_world, tag, flags (1 cancelled, 2 error, 4 truncated) |

Implementation: `ompi/mca/pml/base/pml_base_events.[ch]`; raise sites in `pml/ob1` (next to
the existing activate/complete events and the inline-send path) and `pml/ucx`.

| Test | Result |
|---|---|
| New unit test `ompi/test/t/mpi_t_event_pml_p2p.c` (non-blocking pair, any-source, synchronous blocking send; checks peer, tag, bytes, flags), `pml ob1` and `pml ucx`, singleton and `mpirun -n 1` | 16/16 checks pass in all four runs (job 10371) |
| 2-node probe of the four events, both PMLs | events delivered; internal collective messages visible with tags −12 and −16 |
| Bug found by the probe and fixed | UCX receive tags were read unsigned (16777204 instead of −12) |
| Debug build with the changes | builds without errors (job 10370) |

Known limits (also in the plan): under `pml ucx` a non-blocking send raises `send_start` but no
`send_complete` (the UCX completion callback knows neither communicator nor peer; WP-U);
`mrecv`/`imrecv` report `MPI_ANY_TAG`; a UCX
receive that matches immediately raises `recv_complete` before `recv_start` (pair by token).

### 3.5 WP-B: collective algorithm event (branch `mpit/coll-events`)

One event, `ompi.coll_algorithm_selected`, bound to a communicator, level 4. Payload: request
(non-blocking collectives), msg_size (bytes per process), parent_comm, operation (`COLLTYPE`
number), algorithm (component specific id), component (1 basic, 2 tuned, 3 han, 4 libnbc, ...),
comm_size, root, level (0 user communicator, 1 inter-node, 2 intra-node helper of HAN).
For `tuned` and `libnbc` the algorithm id is the value of the control variable
`coll_<component>_<operation>_algorithm`, so the name comes from that variable's enumeration;
no new enumeration was needed.

Implementation: `ompi/mca/coll/base/coll_base_events.[ch]`; raised in the 14 `tuned`
`*_intra_do_this` functions (every fixed and dynamic decision ends there), in `libnbc` for
`ibcast`, `iallreduce`, `ireduce`, `iallgather` (with the request token), and at the dynamic
dispatch of `han`. HAN registers its helper communicators; their events are delivered to
registrations on the **user** communicator (a tool cannot reach the helper communicators), with
`level` 1/2 and `parent_comm`.

| Test (job 10379, `cluster/test_coll_events.sbatch`, 2 nodes x 2 ranks, new test `mpi_t_event_coll_algorithm`) | Result |
|---|---|
| `coll ^han`, `pml ob1` and `pml ucx`: bcast, allreduce, barrier events with right operation, communicator size, message size | PASS |
| forced `tuned` bcast algorithm 6 and 3 (`coll_tuned_use_dynamic_rules 1`): reported id equals the forced id | PASS |
| default (HAN active): HAN decision at level 0; tuned and libnbc algorithms on the helper communicators at level 1 and 2 with `parent_comm` | observed in the event log; the test checks the level-0 events |
| singleton run | skips (needs 2 processes) |

Bugs found while testing: HAN events were first bound to the helper communicators, where no tool
can register; they are now delivered to the user communicator. The test first matched the
internal allreduce of communicator creation; it now matches by message size.

Other components (commit after `bc44b7a1b5` on the same branch): `basic` (thin wrappers around
the linear base algorithms; ids 1 linear, 2 logarithmic, 3 inter-communicator), `adapt`
(`ibcast`/`ireduce`, tree type as id, with request), `xhc`, `acoll`, `ucc` (id 1: the algorithm
choice happens inside the component). `coll/sm` does not exist in this Open MPI version.

| Test (job 10385/10392, `cluster/test_coll_events.sbatch`) | Result |
|---|---|
| `coll basic,libnbc,self`: bcast/allreduce/barrier events from component `basic` | PASS |
| `coll_adapt_priority 100`: bcast event from component `adapt` | PASS |
| `coll_xhc_priority 100` (one node, 2 ranks): events from `xhc` | PASS |
| `coll_acoll_priority 100 --mca coll_acoll_comm_size_thresh 2` (acoll is off below 16 ranks): events from `acoll` | PASS |
| `ucc`: no UCC runtime here, so only a syntax check of all `coll/ucc` sources against the UCC 1.7.0 headers (`cluster/ucc_syntax.sbatch`, job 10390) | no errors or warnings; **never run** |

Regression after WP-A and WP-B (dev debug build): `ompi/test/t` 24 PASS, 1 SKIP (the new
2-rank collective test in its singleton run); `test/util` 33/33 PASS (job 10393).
`mpi_t_stress` (10000 MPI_T init/finalize cycles) is very slow under `make check` on the BeeGFS
build tree (state D, waiting for I/O; one run was cancelled after 30 min) but passes when run
directly (2 min 15 s, job 10383); the per-cycle cost is the same as for unmodified upstream
(13.8 vs 13.2 ms per cycle, job 10382, `tests/mpit_cycles.c`). A build tree on node-local disk
would avoid this; it was not repeated.

Known limits: `libnbc` reports only four operations and, for persistent collectives, at
initialisation instead of every start; `han` ids are 0 (default task based) and 255 (default
simple) when no algorithm table entry is selected; `xhc`, `acoll`, `ucc` report no sub-algorithm;
`ucc` non-blocking operations and `adapt`/`libnbc` persistent variants are not covered.

### 3.6 Tool milestone G1: store, monitor thread, file sink, `MPI_Init`/`MPI_Finalize` wrappers

Code in `src/core/` (`record.h` 128-byte record, `store.[ch]` lock-free segment store and monitor
thread, `file_sink.c`) and `src/pmpi/init.c`; format in `docs/LOG_FORMAT.md`, reader
`tools/edumpi_dump.py`. A record is claimed with one atomic add and written into by pointer, also
later by another thread; segments of 2048 records are written and unmapped by the monitor thread
once all their records are complete (default every 500 ms, `EDUMPI_FLUSH_MS`); an open record
keeps only its own segment in memory. The tool is injected with `LD_PRELOAD=libedumpi.so`.

| Test | Result |
|---|---|
| `tests/test_store.c`: 8 threads, 8,000,000 records on macOS (2.4 million flushed while running), every 1000th record kept open and completed later by another thread | all records exactly once, content intact, 0 dropped |
| same test on the cluster (4,000,000 records, job 10398) | PASS |
| `tests/test_init.c` (plain MPI program, tool via `LD_PRELOAD`), 2 nodes x 2 ranks, Open MPI `dev-dbg` | 4 files with correct header (rank, world size, node) and trailer |

Not in G1: PostgreSQL binary COPY (planned as G1b, the old `pgcopy.c` is in `legacy/`), wrapped MPI
calls (G2), MPI_T (G3 onwards). Segments are `munmap`ed after writing; recycling them (as the
`eduhpx_mpi_data` branch does to avoid page-fault cost) is not done yet and matters for the
overhead measurement.

### 3.7 Tool milestone G2: PMPI wrappers generated from one table

`tools/gen_pmpi.py` holds a table of 70 MPI calls (blocking and non-blocking point-to-point,
send-receive incl. MPI 4 `Isendrecv`, blocking and non-blocking collectives incl. neighbour
collectives, one-sided incl. request-based) with, per call, the expressions for bytes sent,
bytes received, peer and communicator; it generates `src/pmpi/wrappers.c`. By hand in
`src/pmpi/track.c`: caches of communicator and window (label, rank, size, world-rank translation,
dropped at `MPI_Comm_free` / `MPI_Win_free`), the request table, and the wrappers of `Wait`
(recorded as its own call, as in the fork), `Waitall/any/some`, `Test*`, `Request_free`.
A non-blocking call leaves its record open; the wait or test that observes completion fills
`done_ns` (and, for a receive, the real sender and the received bytes) and completes it.

| Test (job 10399, `tests/test_calls.c` with known traffic on 4 ranks over 2 nodes, `tests/check_calls.py`) | Result |
|---|---|
| `Send/Recv` ring 1000 B, `Irecv(ANY_SOURCE)/Isend` 800 B with `Waitall`, `Sendrecv` 64 B, `Bcast` 400 B (root and others), `Allreduce` 80 B on world and on a split communicator, `Gather`, `Alltoallv`, communicator labels for world/split/dup, `Ibcast` + `Wait`, `Put` 40 B | 60 of 60 checks PASS (15 per rank): sizes, world-rank partners, real sender of an any-source receive, completion after start, no open record at the end |

Limits of this PMPI-only layer (by design; the MPI_T backend replaces them): the completion time of a
non-blocking call is when the wait or test returned, not when the message arrived; collective
byte counts are computed from the arguments, not from the library's internal messages; no
algorithm, no peer bitmap, no late sender/receiver; neighbour collectives count one neighbour;
the `_c` large-count variants are not wrapped (persistent requests are, section 3.16);
`MPI_Wait*`/`Test*` of persistent or generalized requests are not tracked.

### 3.8 Tool milestone G3: MPI_T backend

`src/mpit/mpit.c`: before `PMPI_Init` the tool calls `MPI_T_init_thread`, looks up the events by
name (`ompi.pml_send_start`, `_recv_start`, `_send_complete`, `_recv_complete`,
`ompi.coll_algorithm_selected`, `ompi.mpi.communicator_created/_freed`), checks their element
counts and byte offsets, and registers the five communicator-bound events on `MPI_COMM_WORLD`,
`MPI_COMM_SELF` and, from the `communicator_created` callback, on every new communicator (this
includes the helper communicators HAN creates). A missing event (stock Open MPI) switches the
tool to PMPI only (`EDUMPI_MPIT=0` does the same by hand). Callbacks make no MPI calls and read
the payload with `MPI_T_event_copy`. The clock of the event source is mapped to `CLOCK_REALTIME`
once at start (best of 7 back-to-back samples); drift is not corrected yet.

What the events add to the records (flags `MPIT_SUM`, `EVENT_DONE`, field `coll_alg`):

| Data | Source | Replaces |
|---|---|---|
| arrival time, real sender and received bytes of `Irecv`/`Recv` | `pml_recv_complete` of a user message, found through the request token (= the `MPI_Request` handle; an event that arrives before the call returned is stashed and applied when the request is entered) | time of the wait or test |
| collective `send_bytes`/`recv_bytes` | sum of the library's internal messages (negative tag) seen by this thread during the blocking call | bytes computed from the arguments |
| collective partner bitmap | world ranks from `pml_send_start` with a negative tag | not available |
| collective algorithm (`coll_alg[0..2]`: user, inter-node, intra-node communicator) | `coll_algorithm_selected`, level 0/1/2 | not available |

| Test (jobs 10404, 10408; `tests/test_calls.c`, 4 ranks over 2 nodes; checker with `EXPECT_MPIT=1`) | Result |
|---|---|
| `pml ob1`, `pml ucx`, `pml ob1 --mca coll ^han`: Irecv and Recv completion from the event with sender and bytes; Allreduce and Alltoallv have internal byte sums and non-empty partner bitmaps; every collective has an algorithm (HAN: `3.0`, inter-node `2.3`/`4.1`, intra-node `2.3`/`2.5`; without HAN `2.x`) | PASS |
| `EDUMPI_MPIT=0` (PMPI only) | PASS (records as in G2) |

Bugs found on the way: `communicator_created` carries the context id first and the handle second
(the first version read the wrong element and registered bogus handles: 4 of 19 communicators
instead of all); the UCX persistent requests were the last PML path without the common events
(closed in the fork, branch `mpit/pml-common-events`, test extended). Not done: non-blocking
collectives get their algorithm only if the event is raised inside the call (libnbc does), no
byte sums (the schedule runs later); late sender/receiver (G4); PostgreSQL sink (G1b).

### 3.9 Tool milestone G4: late sender and late receiver

With `pml ob1` the tool also registers `ompi.pml_ob1_request_activate`, `_posted_match` and
`_transfer` (optional; absent with `pml ucx`). During a user point-to-point call the activation
event stores token, record and event time; `posted_match` of the same token gives
`late_sender_ns` (the receiver waited from the activation until a message matched), the first
`transfer` gives `late_receiver_ns` (rendezvous: the sender waited from the activation until the
receiver took part; an eager send has no `transfer` event and therefore 0). Entries are dropped at
the completion event and when a recycled request structure is activated again. Rules from the
WP-0 measurements (section 19 of the plan).

| Test (job 10409, `tests/test_late.c` with 300 ms delays, `pml ob1`, tcp, 2 nodes) | Result |
|---|---|
| A: sender sleeps 0.3 s, receiver blocks in `MPI_Recv` | late sender 300.2 ms; no late receiver for the eager message |
| B: 4 MiB rendezvous, receiver sleeps 0.3 s | late receiver 300.4 ms at the sender; late sender 0.2 ms |
| C: 8 B eager to a late receiver | late receiver 0.0 ms |

Limits: ob1 only (as in the fork: with UCX the matching is inside UCX; WP-U); persistent
requests and non-blocking calls whose `Irecv` returns before the match are handled through the
token, not tested separately; receives that match in the unexpected queue (message first) have
late sender 0 by definition.

### 3.10 Tool milestone G1b: PostgreSQL sink, algorithm names

`src/core/pg_sink.c` (build with `make PG=1 PQINC=... PQLIB=...`) streams records by binary `COPY`
into the **unchanged** table `edumpi_running_data` of EduStore: same environment variables
(`DB_HOST`, `DB_PORT`, `DB_USER`, `DB_NAME`, `DB_PW`, run id `SLURM_JOBID` or `EDUMPI_RUN_ID`,
`EDUMPI_PROGRAM`), rank 0 inserts the run, every rank its `edumpi_cluster_info` row, rank 0 sets
`end_time` at the end. Row semantics as in the fork: `time_start` rounded to the second, `time_end`
and `time_diff` exact, `MPI_Irecv` ends at the arrival, a send still in flight gets an extra
`MPI_Isend_done` row, `coll_partnerranks` is a 50-byte bitmap (longer for more than 400 ranks)
and empty for point-to-point. `EDUMPI_SINK=file|pg|both` (default `pg` when `DB_HOST` is set).
Algorithm names come from the enumerations of `coll_tuned_<op>_algorithm` and
`coll_libnbc_i<op>_algorithm` read through MPI_T at start (`tuned recursive_doubling`,
`libnbc linear`, `basic log`, `HAN(inter: libnbc linear, intra: tuned knomial)`).

| Test (job 10414, `cluster/tool_pg_check.sbatch`: private PostgreSQL 17 server on the node, listening on 127.0.0.1 only; 4 ranks; `tests/sql/check_calls.sql`) | Result |
|---|---|
| one run row with end time, four cluster rows; `MPI_Send`/`Recv` sizes and partners; `MPI_Irecv` row ends at arrival; 8 collective `Allreduce` rows with algorithm text; 50-byte bitmaps; `MPI_Put` as one-sided; `time_start` whole seconds; no row ends before it starts; processor name and rank filled | 11 of 11 PASS |

Not tested: TimescaleDB itself (the test uses the plain table definitions; the GUI and the
continuous aggregates were not run against rows of the new writer), several nodes writing at once
to one server, very large runs. (Correction 2026-11-15, see 3.24: the earlier remark that rows are batched per
monitor flush was wrong for visibility; rows became visible only at `MPI_Finalize`.)

### 3.11 Overhead (first measurement, WP-H level L1 microbenchmark)

`tests/bench.c`, `cluster/tool_overhead.sbatch`: 4 ranks on 2 nodes, 20000 iterations, median of 7
repetitions, three runs per cell, optimized build of the fork (`dev-rel`, job 10426). Time per operation in
microseconds; percentages are against "no tool".

| Operation | UCX none | UCX PMPI only | UCX MPI_T | ob1 none | ob1 PMPI only | ob1 MPI_T |
|---|---|---|---|---|---|---|
| 8 B ping-pong (one way) | 1.87 | 2.52 (+35 %) | 6.18 (+230 %) | 3.69 | 4.18 (+13 %) | 11.7 (+217 %) |
| `Allreduce` 32 B | 13.8 | 18.8 (+36 %) | 47.4 (+243 %) | 24.3 | 28.3 (+16 %) | 70.6 (+190 %) |
| `Irecv`+`Isend`+`Waitall` 8 B | 2.46 | 3.83 (+56 %) | 15.3 (+520 %) | 3.52 | 5.18 (+47 %) | 21.7 (+520 %) |
| `Bcast` 64 KiB | 70.1 | 71.6 (+2 %) | 80.3 (+15 %) | 66.4 | 67.4 (+1 %) | 99.8 (+50 %) |

What the measurement showed:

- These are the worst case: operations of 2 to 25 microseconds, so every microsecond of the tool is
  visible. For the 64 KiB broadcast the PMPI-only layer costs 1 to 2 percent. The fork with the built-in
  measurement reported +7 to +9 % for a many-small-calls AMT workload; that benchmark has not been run with
  this tool yet, so no comparison is claimed.
- **The clock was the first big cost.** The compute nodes use the HPET clock source, so `clock_gettime`
  takes 1.26 microseconds (`tests/costs.c`, job 10420). The first version needed two stamps per call:
  PMPI only cost +4.6 microseconds per call. A calibrated TSC clock (re-anchored by the monitor thread; stays
  within 0.7 to 2 microseconds of `CLOCK_REALTIME`, tested in `test_store`) brought it to +0.6. A lock-free
  request table and thread-local caches for communicator and datatype lookups took `Irecv/Isend/Waitall`
  from +3.8 to +1.4 microseconds per iteration.
- **The MPI_T layer is the larger part** (+4 to +8 microseconds per ping-pong half). With `pml ob1` the tool
  registers 8 event types per communicator, a user message raises about 6 of them, and HAN adds internal
  messages for every collective. The library takes one `clock_gettime` per raised event; an experiment
  (branch `mpit/event-fast-clock` in the local clone, not pushed) that took the event time stamps from the TSC
  (`mpit-fast` in the job output) brought **no measurable gain** (UCX ping-pong 6.2 to 7.0, ob1 11.7 to 11.5), so
  the cost is not the library's clock but event delivery and the callbacks. The branch is not proposed.
- Not yet done: reduce what is registered (for example only the activate/match/transfer events of user
  requests, or a switch for matching data), profile the callback path, repeat on a workload with a realistic call
  rate, measure the library with events registered but without the tool.

### 3.12 MPI Forum Tools WG "Entities & Sets": what is covered

Review of 2026-11-12 against the WG slides (details and the planned work: section 20 of
`EDUMPI_T_DEVELOPMENT_PLAN.md`). This section was missing from earlier versions of this report.

| WG idea | State |
|---|---|
| Set to track handles: created / freeing events, registration inside the handler | communicators: used and tested (event handles are allocated in the `communicator_created` callback). Requests: `REQUEST_CREATED` / `REQUEST_FREEING` and a request-bound PVAR bound in the handler, tested for ob1 (section 3.14) |
| Set for request states: activated, completed, cancelled, freed | all four as generic events (`request_activated/completed/cancelled`, `request_freeing`): completed/activated for libnbc, cancelled for ob1 and ucx p2p (section 3.17); PML requests also report the envelope with `ompi.pml_*_start` / `_complete` |
| TRANSFER set and tracking the p2p messages of a collective | blocking collectives: byte sums and partner bitmap from internal messages. Non-blocking collectives: byte sums, partner bitmap and completion time from the `parent` token and the REQUEST set (WP-B2, section 3.13) |
| Request lifetime problem (binding to a short-lived request) | solved in the library for libnbc and ob1 (sections 3.14, 3.15). In the tool avoided for point-to-point requests by correlating events through the request token, including a request that completes before the call returns. The test loop that would prove it (10^6 one-byte operations) is not written |
| Dummy requests, token rules | observed (token 0 for operations without an own request, tokens are reused) but only described in the plan |
| Semantic set names | Open MPI names are hard-coded in the tool; no name table |

The database row is now reproducible from events for blocking calls, non-blocking point-to-point calls and non-blocking collectives of libnbc (section 3.13); `coll/adapt` and persistent collectives are open.

### 3.11a Overhead, second round: one core more per rank, MPI_T thread level

Two corrections to the first measurement (job 10429, same benchmark, `dev-rel`):

- **The tool needs a core for its monitor thread.** The compute nodes are AMD Opteron 6272, 4 sockets x 16
  cores, **no SMT** (1 thread per core): as with the original EduMPI (two processes per rank), the monitor
  thread of a rank must not share its core. The first measurement let Open MPI bind each of the two ranks per
  node to a single core, so the monitor thread competed with the rank. Now every rank gets two cores
  (`--map-by ppr:2:node:PE=2 --bind-to core`) in **all** columns including "no tool". Use the same
  setting for real runs.
- **MPI_T thread level.** The tool had requested `MPI_THREAD_MULTIPLE` for MPI_T before `MPI_Init`; this makes
  the library use thread-safe code paths for every message (+1.5 to +3 microseconds per small message). The default is now
  `MPI_THREAD_SINGLE`; `EDUMPI_MPIT_THREADS=1` selects `MULTIPLE` for programs that create communicators
  from several threads (columns "MT").

Time per operation in microseconds (run 2 of 3; percentages against "no tool"):

| Operation | UCX none | UCX PMPI only | UCX MPI_T | UCX MPI_T, MT | ob1 none | ob1 PMPI only | ob1 MPI_T | ob1 MPI_T, MT |
|---|---|---|---|---|---|---|---|---|
| 8 B ping-pong (one way) | 1.73 | 2.20 (+28 %) | 5.27 (+205 %) | 5.43 | 3.22 | 3.66 (+14 %) | 7.26 (+125 %) | 9.76 |
| `Allreduce` 32 B | 12.8 | 13.7 (+7 %) | 30.3 (+137 %) | 37.7 | 21.7 | 22.8 (+5 %) | 44.9 (+107 %) | 59.2 |
| `Irecv`+`Isend`+`Waitall` 8 B | 2.16 | 3.24 (+50 %) | 9.29 (+330 %) | 10.7 | 3.65 | 4.64 (+27 %) | 13.6 (+273 %) | 17.3 |
| `Bcast` 64 KiB | 68.5 | 74.8 (+9 %) | 75.9 (+11 %) | 77.8 | 63.0 | 65.0 (+3 %) | 82.4 (+31 %) | 95.9 |

Event selection (first round, job 10427, before both corrections, ranks sharing a core): with `pml ob1`
the matching events (`request_activate`, `posted_match`, `transfer`) cost about 3 microseconds per ping-pong
half (12.1 to 9.0 when switched off with `EDUMPI_MATCHING=0`, which also removes late sender/receiver);
registering only `send_start` and `recv_complete` costs 9.5, only the algorithm event adds nothing to
point-to-point traffic but +10 to +17 microseconds to a 32 B `Allreduce` under HAN (many internal collectives
per call, each raising the event). Not yet remeasured with the two corrections.

Both corrections changed no results: the correctness tests were repeated on the optimized build (job 10430,
all PASS).

### 3.13 Non-blocking collectives (WP-B2) and the entity sets

Done with the structure of the plan (section 7 and 20): the Open MPI names are reached through a **name table**
of semantic set names (`src/mpit/names_ompi.h`: `P2P_SEND_START`, `P2P_RECV_COMPLETE`, `COLL_ALGORITHM_SELECTED`,
`MATCH_POSTED`, `TRANSFER_STEP`, `REQUEST_COMPLETED`, ...; `EDUMPI_DEBUG=1` prints it with "found / not available"
per event). Library side (fork, branch `mpit/coll-nbc-events`): the generic **REQUEST set** with a `kind` element
(`ompi.mpi.request_activated` / `ompi.mpi.request_completed`, kind collective for libnbc requests) and the **parent**
token in the `pml_send_start` / `pml_recv_start` events (the collective request on whose behalf a message is sent).

| Test | Result |
|---|---|
| fork test `mpi_t_event_request_state` (2 nodes x 2 ranks): one activated and one completed event of kind collective, same token as the `MPI_Request` handle, completed after activated, every internal send names the request as parent | PASS on `pml ob1` and `pml ucx` (job 10436) |
| `tests/test_nbc.c` + `check_nbc.py`: an `Iallreduce` alone and the same `Iallreduce` overlapped with a second `Iallreduce`, a blocking `Allreduce` of the same size and a `Sendrecv` ring must have identical byte sums and partner bitmaps; total bytes sent = total received; completion time from the request event | PASS on ob1 and ucx (job 10434) |
| all earlier tool tests | PASS |

Bug found by this test (tool, not library): `MPI_Wait` removed the request from the table before calling
`PMPI_Wait`, so everything that happens during the wait (later schedule rounds, the completion event) lost its
record. Entries are now removed after the wait.

Now covered: byte sums, partner bitmaps and completion time of non-blocking collectives; non-blocking collectives
are at parity with blocking ones for the MPI_T data. Not covered: persistent collectives (`MPI_*_init`, `MPI_Start`
are not wrapped), `coll/adapt` non-blocking operations (no parent token there), kinds other than collective in the
REQUEST set, REQUEST_CREATED / REQUEST_FREEING and request-bound PVARs (WP-C).

### 3.14 WP-C: request lifetime events and a request-bound PVAR (fork branch `mpit/request-events-pvars`)

The mechanism of the WG slides 5, 6 and 8, in the library: `ompi.mpi.request_created` / `ompi.mpi.request_freeing`
(set HANDLE for requests, not bound to an object; payload request handle, communicator, kind, flags), raised for
non-blocking and persistent requests of ob1, ucx and libnbc, never for the internal requests of blocking calls and not
for the shared pre-completed ("dummy") request of an operation that completes inline. The freeing event comes before
the request is released. The request-bound PVAR `pml_ob1_request_bytes` (class size, `MPI_T_BIND_MPI_REQUEST`) is
bound in the created handler and read in the freeing handler.

| Test (job 10450, `mpi_t_event_request_handle`, 2 nodes x 2 ranks, 200000 iterations, plus singleton) | Result |
|---|---|
| p2p loop on ob1 and ucx: created and freeing events match one to one, same tokens, every created request freed; about half of the one-byte requests are dummy requests without events | PASS |
| persistent requests: one created per request, not per start; one freeing | PASS |
| Ibcast loop: created = freeing | PASS |
| ob1: PVAR bound in the created handler for every request, read in the freeing handler, value 1 byte (200001 of 200001 receives, sends 1 byte) | PASS |

Found on the way: (1) the library refused to bind any variable to ob1 or libnbc requests, because the object check
accepted only the class named `ompi_request_t` (fixed: accept derived classes); (2) a request variable must be a
size, not a counter: a counter reports the change since the bind and the recycled request object still holds the
value of its previous use; (3) an eager send never updates `req_bytes_delivered` (a completed send reports the message
size). Not done: a request-bound PVAR for ucx and for collective requests, `REQ_INTERNAL_MESSAGES` and `REQ_WAIT_TIME`, the
tool using bound PVARs (it uses the tokens of the events), the rule "a tool must accept a handle it never saw
created" in the tool, and the other request kinds (one-sided, I/O, generalized, partitioned).

### 3.15 Request-bound PVARs for non-blocking collectives (the slide-5 scenario)

`coll_libnbc_request_messages` and `coll_libnbc_request_bytes` (fork, branch `mpit/request-events-pvars`): per peer
counters of what the schedule of a libnbc request sent, bound to the `MPI_Request`; allocated in the handler of
`ompi.mpi.request_created`, read in the handler of `ompi.mpi.request_freeing`. This is the way the WG slides propose
for tracking the internal messages of a non-blocking collective (slide 5: today EduMPI uses
`pml_monitoring_messages_count`, which is bound to the communicator and cannot separate overlapping operations).

| Test (job 10457, `mpi_t_pvar_coll_request`, 2 nodes x 2 ranks, ob1 and ucx) | Result |
|---|---|
| two overlapping `Iallreduce` (80 B and 800 B) with a blocking `Allreduce` and a `Sendrecv` ring between start and wait: handles bound in the created handler, read in the freeing handler | PASS |
| per-peer messages and bytes of each request equal the counts derived independently from the `pml_send_start` events that name the request as parent | PASS |
| nothing leaks between the two requests (800 B request moved more than the 80 B one) | PASS |
| binding the variable to a point-to-point request is refused (and does not crash) | PASS |

Library bug found: `mca_base_pvar_handle_alloc()` crashed when a variable refused the object it was bound to
(the destructor removed the half-created handle from a list it was never in); fixed. Two routes now exist for the same
data: the events with the parent token (used by the tool today) and the request-bound PVARs; the test checks that they
agree. The tool does not use the bound variables yet. Still no such variable for `coll/adapt`, ucx or other request kinds.

### 3.16 Persistent requests in the tool; UCX event order

`MPI_Send_init`, `Bsend_init`, `Ssend_init`, `Rsend_init`, `Recv_init` and the MPI 4 `*_init` of all collectives (97
generated wrappers in total) are recorded like any call (one record each, as in the fork) and remember what the request
stands for in a template table (communicator, kind, bytes, partner, any-source, operation; for a collective also the algorithm,
which the library chooses at `*_init` and reports with the request token). `MPI_Start` / `MPI_Startall` (hand written, `src/pmpi/track.c`)
write **one record per activation** (function `MPI_Start`, flag `PERSISTENT`) with the template's data, keep it open
like a non-blocking call and finish it from the completion events or the wait. `MPI_Request_free` drops the template.

| Test (`tests/test_persist.c`, `check_persist.py`, 2 nodes x 2 ranks, ob1 and ucx) | Result |
|---|---|
| persistent send/receive ring started 5 times: 10 activation records with 100 B, correct partners, completion time from the wait or the events; persistent `Allreduce` started 3 times: MPI_T sums, algorithm from the init, completion from the request event | PASS |

Library fix found by the repeated runs (fork, branch `mpit/request-events-pvars`): with `pml ucx` a receive that matches an
unexpected message completes inside the posting call, so `recv_complete` was raised before `recv_start`; the tool could not attribute that
message and a non-blocking collective lost 80 bytes in one run of three. The completion callback now leaves the event to the
poster, which raises `recv_start`, `request_created` and `recv_complete` in the order of the request's life (done for
`MPI_Irecv`; the blocking receive and `imrecv` keep the old order, which the tool does not depend on). The correctness checks were run three times in
a row afterwards without a failure. Also: the check "request ended before the wait returned" compared two different clocks
with 1 microsecond tolerance and failed sporadically; it now allows 100 microseconds (the mapping error of the event clock).

### 3.17 Request states of the entity set: cancelled, freed; the TRANSFER set

`ompi.mpi.request_cancelled` (generic, bound to a communicator; ob1 receives, ucx receives and sends) completes the request states of
WG slide 7 together with `request_activated`, `request_completed` and `request_freeing` (= REQUEST_FREED). Test
`mpi_t_event_request_cancel` (one process, job 10468): created, cancelled and freeing events with the same token in this order,
status cancelled, on ob1 and ucx: PASS. The tool does not use the cancelled event yet.

TRANSFER set (slide 4): no generic events were added. Data movement is visible only inside a PML that does its own protocol: ob1
reports `transfer_begin`, `transfer` and `transfer_end` per request (used by the tool for the late-receiver time, section 3.9);
the ucx PML hands the message to UCX and has no steps to report, so a portable TRANSFER set cannot be provided there. The plan
keeps the semantic names (`REQUEST_TRANSFER_BEGIN/STEP/END`) as an optional set that an implementation supports completely or not
at all, which is what the WG asks for; the tool's name table lists `TRANSFER_STEP` as optional.

### 3.18 Generic ACTIVATED / COMPLETED for point-to-point requests

`ompi.mpi.request_activated` and `ompi.mpi.request_completed` were raised for libnbc requests only. They are now raised from the
shared PML helpers (`pml_base_events.h`), so ob1 and ucx report them next to the envelope events `pml_*_start/complete`, with kind 0
(send) or 1 (receive), the request handle as token, and the flags PERSISTENT (restart with `MPI_Start`) and BLOCKING (internal
request of a blocking call, which has no created/freeing event). Operations without an own request (inline completion, "dummy
request") report nothing. For ucx the gates in front of the raise helpers also look at the generic events
(`mca_pml_base_event_wanted_for`); before that, registering only the generic pair gave no events under ucx.
Test `mpi_t_event_request_pml_state` (one process, self communicator): non-blocking receive and send, persistent send started twice;
PASS on ob1 and ucx (jobs 10474 to 10477). Fork commits 4d73c777b5, baeee02010 on `mpit/request-events-pvars`.
Note (2026-11-21, Otus): the ucx PASS holds for single-process runs only, where the send completes inline. On 4 ranks over 2
nodes a non-blocking ucx send raises `request_activated` but no `request_completed` (same cause as the missing `send_complete`).
Collective requests are not affected.
The earlier tests (request state, request-bound PVARs, lifetime with 200000 iterations, cancelled) still pass on both PMLs.
The tool does not use the generic pair for point-to-point requests (it keeps the envelope events); the pair is for other tools and
for the WG document.

### 3.19 Differential test against the original fork (G5, first round)

Job `cluster/tool_vs_fork.sbatch` (10481): the same programs (`test_calls`: blocking and non-blocking p2p, Sendrecv, collectives on
world/split/dup communicators, one-sided; `test_nbc`) run with the original EduMPI fork (Open MPI 5.0.11rc1, qentry, installation
`~/EduMPI_Testumgebung` used read-only) and with the new tool on the MPI_T fork build; both on ob1/sm, 4 ranks, into two databases of a
private PostgreSQL server on 127.0.0.1. `tests/compare_rows.py` compares per (rank, function) the number of rows, type, send and receive
bytes, partner and bitmap (no times, no algorithm text). 60 groups; 44 are identical. The other 16 are understood:

| Group | Fork | Tool | Reason |
|---|---|---|---|
| `MPI_Iallreduce` (4 ranks) | 120 / 1200 bytes per rank | 160 or 80 / 1600 or 800 | different Open MPI versions choose different algorithms (`ared_binomial` against libnbc `binomial`); the sums over all ranks are equal (480 and 4800 bytes), the bitmaps differ with the algorithm |
| `MPI_Alltoallv` | send 0, empty bitmap | send 12, bitmap of the partners | the fork does not evaluate the count arrays; the tool takes them from the arguments and the bitmap from the messages |
| `MPI_Put` | 80 / 80 | 40 / 0 | the fork counts the one-sided traffic on both sides; the tool reports the 40 bytes of the origin |
| `MPI_Isend_done` (extra rows) | none | one per rank | the tool writes the synthetic completion row of a send that was still in flight; the plan names a compile-time option `EDUMPI_SEND_COMPLETION` of the fork for these rows (not checked in the fork source) |

Two real differences were found and fixed: `MPI_Sendrecv` took the source of the receive as partner (the fork: the destination); a blocking
receive now only sets the partner from the sender when it is MPI_ANY_SOURCE. Not changed: `partnerrank` of collective rows (the fork
stores one internal peer, the tool -1; the bitmap is the information) and one more `MPI_Barrier` row of the fork (9 against 8 rows in total) is not explained yet.
The algorithm names differ in form (`recursive_doubling` against `tuned recursive_doubling`) and, between Open MPI versions, in the
decision (`binary_tree` against `binomial`); a same-version comparison needs the fork port to main, which does not exist.

### 3.20 coll/adapt: attribution of Ibcast and Ireduce

The messages of `coll/adapt` are posted from its callbacks (any thread, during progress) and carried no parent. The fork now sets the
thread-local parent to the collective request around each `isend`/`irecv` of `coll_adapt_ibcast.c` and `coll_adapt_ireduce.c` (10 sites)
and raises created / activated / completed / freeing for the adapt request. Test `test_adapt` + `check_adapt.py` (job
`cluster/tool_adapt_check.sbatch`, `--mca coll_adapt_priority 100`, 4 ranks on 2 nodes): A alone and A overlapped with a second
non-blocking collective, a blocking one and a Sendrecv have identical byte sums and partner sets; B (10 times the count) moves 10 times
the bytes; bytes sent by all ranks equal bytes received; the completion time comes from the request event. PASS on ob1 and ucx
(job 10484). Fork commit on `mpit/request-events-pvars`.

### 3.21 Whole-tree `make check` of the fork

Job 10478 (debug tree, `make -k check` over the whole tree, sources of 2026-11-12 evening). All directories passed except two tests:
`mpi_t_event_request_pml_state` failed because the job had copied the sources before the test was corrected (the corrected test passes on ob1
and ucx, job 10477); `mpi_t_stress` (10000 MPI_T init/finalize cycles) had not finished after 90 minutes under `make check` on BeeGFS and was
killed by hand; it is known to be slow there and passes standalone (section 3.3). Everything else: PASS or SKIP, no ERROR. The tests added after
this run (`test_adapt`, the adapt change) were run separately (3.20).

### 3.22 Overhead, third round: where the cost is and what was changed (2026-11-12 night)

Method: `cluster/tool_overhead_sets.sbatch` (event sets by `EDUMPI_EVENT_MASK`), `tool_overhead_nop.sbatch` (`EDUMPI_CB_NOP=1`: the tool
callbacks return at once, so only the library's delivery is measured), `tool_callgrind.sbatch` (instruction profile), 4 ranks on 2 nodes,
2 cores per rank, `bench` as in 3.11a. Times in microseconds (run 2 of 3).

Findings
- Of the extra 3.4 us per ping-pong half (ucx, all events), **the library's event delivery is about 3.0 us and the tool's callbacks about
  0.6 us** (`all-nop` 5.2 against `all` 5.8, `pmpi` 2.2). With ob1 the same: 3.1 us delivery, 1.2 us callbacks. The time stamp is not the
  cost (3.11). Per event the library needs about 0.5 us: two round trips of the global event lock, six atomic reference counts, the
  instance from the free list and the payload copy.
- Callgrind (ob1, all events): 58 % of all instructions are in `mca_base_event_raise_internal` and below it; of that the tool's callback
  is 20 %, `MPI_T_event_copy` 11 %, deferred-free setup/teardown 10 %, mutex lock/unlock 10 %.
- **A bug of the tool**: events of requests that the tool does not track (the internal requests of every blocking call) were put into a
  256-entry stash, which therefore was never empty, so every `MPI_Isend`/`Irecv` scanned 256 entries under a mutex (7 % of the instructions).
  The stash is now direct mapped, events inside blocking calls are not stashed.
- **A regression of mine**: the new generic `request_completed` (3.18) is raised for every point-to-point request, +1.1 to 1.5 us per message
  for a tool that has registered it. It was registered by default for the completion time of non-blocking collectives.

Changes
- Fork (`10af6564c6`): deferred-free lists are constructed only when an object is collected; payloads without padding are copied with one
  `memcpy` (`dense_layout`).
- Tool: stash fix; **lazy registration** (`edumpi_mpit_need`): the generic `request_completed` is registered when the program first calls
  a non-blocking or persistent collective, the send/receive start events (used only for the internal messages of collectives) when it first
  calls any collective. A program that only does point-to-point never pays for them. An explicit `EDUMPI_EVENT_MASK` is taken as given.
  Correctness: `tool_check` (ob1, ucx, nohan, pmpi-only, non-blocking collectives, persistent, late sender/receiver) and `test_adapt`: all PASS.

Result, ping-pong half / `Irecv+Isend+Waitall` (us):

| | ucx | ob1 |
|---|---|---|
| no tool | 1.76 / 2.21 | 3.22 / 3.57 |
| PMPI only | 2.26 / 3.43 | 3.78 / 5.05 |
| MPI_T, start of this session (3.11a) | 5.27 / 9.29 | 7.26 / 13.6 |
| MPI_T, after the generic pair (all events) | 6.54 / 12.0 | 8.81 / 16.5 |
| MPI_T, now (default; `bench` uses collectives, so the start events are on) | 4.65 / 8.3 | 6.90 / 12.4 |

Per event set (ob1, ping-pong half): all events 8.3, without matching events (late sender/receiver then impossible) 6.6, plus without the
request event 5.5, minimal (start, complete, algorithm) 5.3, algorithm event only 4.1. The algorithm events cost about 7 us on a
`Allreduce` under HAN (2 to 3 events, delivery 2 to 3 us each: HAN nests several collectives).

Applications (4 ranks, 2 nodes, 2 cores per rank):
- NPB IS class C (`tool_npb_is.sbatch`, job 10500): ucx 6.69 s without tool, 6.64 s PMPI, 6.64 s MPI_T; ob1 6.52 / 6.45 / 6.47 s. Verification
  successful in all runs. No measurable overhead (compute bound).
- Jacobi stencil `partdiff` with 16 interlines, 200000 iterations (`tool_partdiff.sbatch`, job 10504, before the lazy start events):
  ucx 40.2 s / 40.9 s / 42.4 s (none / PMPI / MPI_T, +5 %), ob1 40.7 s / 42.4 s / 46.6 s (+14 %); with 32 interlines +1 % (ucx) and +1.5 % (ob1).
  Rerun with the final tool (job 10508, lazy start events; medians of 3, the baseline varies by 10 % between runs): ucx 41.2 s / 40.3 s / 42.5 s
  (none / PMPI / MPI_T, +3 %), ob1 43.1 s / 41.9 s / 44.0 s (+2 %).

Not done in this round: the AMT (HPX broadcast) workload of the +7 to +9 % reference (done later, section 3.27); library dispatch with a lock-free snapshot of
the registrations (would remove most of the 0.5 us per event; a change of the upstream event framework, not made here).

### 3.23 GUI prefix (WP-V0 of `../BACKEND_VARIANTS_PLAN.md`, 2026-11-15)

`cluster/make_gui_prefix.sh <ompi-prefix> <new-prefix> <tool-dir>` builds a directory with `bin/mpicc`, `bin/mpirun` and
`lib/libedumpi.so` (PostgreSQL sink). EduMPI_GUI only calls `<path>/bin/mpicc` and `<path>/bin/mpirun`, so this path can be
entered as "cluster EduMPI path" without changing the GUI. `bin/mpirun` preloads the tool into the application ranks only
(`-x LD_PRELOAD=...`) and passes the `DB_*` variables, `EDUMPI_PROGRAM` and `SLURM_JOBID`.

`cluster/gui_like_check.sbatch` (job 10521, `dev-rel` build, private PostgreSQL on 127.0.0.1): runs the lines of the job script
that the GUI writes (env file sourcing, `mpicc`, `mpirun -n 4 --map-by :PE=2 --mca pml ob1`) and `tests/sql/check_calls.sql`:
all checks PASS, 60 rows, 4 ranks, run id = job id.

Finding: the GUI's `--map-by :PE=2` is **rejected** by the runtime of the MPI_T fork on nodes without SMT
(`PMIX_ERR_JOB_FAILED_TO_MAP`, "multiple cpus-per-proc ... BYCORE"); `core:PE=2` is rejected too, `slot:PE=2` works and binds
each rank to two cores (job 10520). The wrapper therefore rewrites `--map-by :PE=N` to `--map-by slot:PE=N`.

Not checked: the real GUI and TimescaleDB (hers); `mpirun` of other users; a frozen MPI build for the prefix (the test used
`dev-rel`, which changes with the fork branch).

### 3.24 Near-real-time visibility in the database (2026-11-15)

Report from a real GUI run: it took very long until anything was shown. Two causes, both in the first version of the writer:

1. **One `COPY` per rank for the whole run.** PostgreSQL shows the rows of a `COPY` to other sessions only when the command ends
   (`MPI_Finalize`). The tests of 3.10 and 3.23 only looked after the run.
2. **Only complete segments (2048 records) were written.** A small program never fills one.

Fix (monitor thread only, the application thread is unchanged): `edumpi_store_flush` now writes every complete record, also from the
segment that is still being filled (new record state `EDUMPI_S_WRITTEN`); an open record (posted receive, call not returned) is
skipped and written when it completes; a segment is freed when all its records are written. New optional sink hook `sync`, called
once after each flush that wrote records: the PostgreSQL sink ends the `COPY` (commit) and starts the next one.

Test `cluster/pg_live_check.sbatch` with `tests/test_live.c` (4 ranks, 8 s, one `Sendrecv` and one `Barrier` per second, one receive
posted for the whole run; a second session counts the rows every ~0.5 s; flush interval 500 ms):

| version | rows seen by a second session |
|---|---|
| before (job 10524) | 0 until the program ended (9.1 s), then all 72 at once |
| after (job 10523) | first rows at 1.8 s, then 8 to 16 rows per second while the program runs, 72 at the end |

`tests/test_store` (8 threads, 1.6 million records, some kept open and completed later) still passes: every record exactly once.

Not measured: the overhead of the new flush (it runs on the monitor thread; the application thread is unchanged, but one commit per rank
and flush interval costs the server a round trip) and the delay with many ranks writing to one remote server. The visible delay is the
flush interval plus the time until the call is complete (`EDUMPI_FLUSH_MS`, default 500); the poll loop of the test has a resolution of
about 0.5 s.

### 3.25 Time zones: start and end of the run (2026-11-15)

Report from a GUI run: the run never showed as finished. The GUI starts its timeline at `edumpi_runs.start_time` and advances it second
by second. The first version of the writer stored `start_time` as a local-time string of the node (as the old backend did), which the
server reads in **its own** time zone, and `end_time` as the server's `now()`. With the nodes on Europe/Berlin and a server on UTC,
`start_time` was one hour **after** `end_time` (job 10532: start_time - first row = +3600 s, end_time - last row = +0.1 s). The old backend
wrote both as local strings, so they were wrong by the same amount and stayed consistent with each other.

Fix: both are now true instants from the clock of the node (`to_timestamp(<epoch>)`), the same clock as the rows, so they do not depend on
the zone of the node or of the server (and not on the clock of the database server). Test `cluster/pg_tz_check.sbatch`, server zone UTC
(job 10533) and Asia/Tokyo (10534): start_time - first row 0.7 / 0.8 s (the first row is rounded down to the full second), end_time - last
row 0.1 s.

Not checked: the GUI itself with the fix (hers); whether anything else in the GUI assumes the old local-string start time.

### 3.26 File variant without monitor thread (WP-V2 of `../BACKEND_VARIANTS_PLAN.md`, 2026-11-15)

`EDUMPI_THREAD=0` (default when the sink is `file`; the database sink keeps the thread): no monitor thread. The application thread that
claims the first record of a new segment tries to write the older segments (try-lock, never waits) and renews the TSC anchor itself
(after 0.1 s, 0.2 s, ... up to 1 s of ticks; one compare per time stamp). `atexit` writes everything when the program never reaches
`MPI_Finalize`. The anchor is now sampled between two TSC reads (middle of the best of three): the first calibration had a rate error of
about 1e-4, which the thread-less mode could not correct quickly (job 10537: 1.2 ms drift over 5 s; after the fix 0.8 us, job 10538).

Checks (jobs 10538, 10540): no additional thread in the process (rank 0: 3 threads without the tool, 3 with `EDUMPI_THREAD=0`, 4 with the
thread); all 5000 `MPI_Allreduce` calls of both ranks in the file in both modes; `tool_check` 15 PASS; `test_store` (8 threads, 1.6 million
records, some kept open and completed later) passes in both modes.

Overhead (job 10541, `cluster/tool_overhead_threads.sbatch`, 2 nodes x 2 ranks, file sink on BeeGFS, median of 3, microseconds, PE = cores
per rank). First finding: writing every segment in the application thread costs about 0.8 us per ping-pong half (the writes to `/data`),
so thread-less mode **holds the records in memory** and writes at `MPI_Finalize` (or when `EDUMPI_MEM_MB`, default 256 per rank, is
reached; `EDUMPI_MEM_MB=0` writes every segment).

| ucx | ping-pong half | Allreduce 32 B | Irecv/Isend/Waitall | Bcast 64 KB |
|---|---|---|---|---|
| no tool, PE=2 / PE=1 | 1.75 / 1.90 | 13.07 / 14.57 | 2.20 / 2.60 | 68.9 / 71.1 |
| PMPI only, no thread, PE=1 | 2.49 | 15.31 | 4.04 | 71.6 |
| MPI_T, thread, PE=2 / PE=1 | 4.67 / 5.41 | 30.15 / 36.93 | 8.04 / 9.74 | 76.7 / 77.6 |
| MPI_T, thread-less (memory), PE=2 / PE=1 | 4.73 / 5.29 | 30.01 / 33.86 | 8.13 / 9.46 | 74.0 / 77.3 |
| MPI_T, thread-less, write every segment, PE=1 | 6.12 | 34.09 | 11.03 | 77.4 |

| ob1 | ping-pong half | Allreduce 32 B | Irecv/Isend/Waitall | Bcast 64 KB |
|---|---|---|---|---|
| no tool, PE=2 / PE=1 | 3.18 / 3.75 | 21.52 / 25.20 | 3.66 / 3.97 | 62.7 / 66.6 |
| PMPI only, no thread, PE=1 | 4.43 | 26.21 | 5.49 | 68.5 |
| MPI_T, thread, PE=2 / PE=1 | 6.89 / 8.72 | 45.30 / 53.08 | 12.50 / 15.41 | 85.3 / 88.4 |
| MPI_T, thread-less (memory), PE=2 / PE=1 | 6.88 / 7.85 | 44.59 / 50.08 | 12.44 / 14.39 | 82.3 / 87.5 |
| MPI_T, thread-less, write every segment, PE=1 | 8.65 | 50.70 | 15.76 | 88.4 |

Reading: held in memory, thread-less equals the threaded variant with two cores and is better than it with one core (ob1 ping-pong 7.85 against
8.72). Not in these numbers: the time of `MPI_Finalize` (the writing happens there) and the memory (128 bytes per call and rank; 256 MB are
about 2 million calls). Risks: a program that is killed (Slurm time limit: SIGTERM, then SIGKILL; `atexit` does not run on a signal) loses the
records that were not written; `EDUMPI_MEM_MB` bounds the loss at the price of writing during the run. A signal handler for SIGTERM is not
implemented.

### 3.27 MPI libraries without MPI_T events; HPX (2026-12-25, Otus)

**Build.** `mpit.c` did not compile with Open MPI 5.0.8, whose `mpi.h` has no event interface of MPI 4.0. The Makefile now tests for it and
builds empty MPI_T functions instead (`EDUMPI_NO_MPIT_EVENTS`): the tool then records with PMPI only. Checked with 4 ranks on one node (jobs 5053725,
5053726): `test_calls` passes with stock Open MPI 5.0.8 and with the fork (`raiseplain`, `cd0c0e0156`), `test_nbc` passes with the fork.
With PMPI only, `test_nbc` fails in the checks of data that only MPI_T can give (internal byte sums, completion events), as before with `EDUMPI_MPIT=0`.

**HPX.** Job 5053601, one node, 48 localities x 4 threads (several threads call MPI), HPX master f00f87de with the parcel events and the parcel id in
the header (HPX pull requests 8977 and 8979), UCX, file sink. Stock Open MPI 5.0.8 (PMPI only, `mpit.c` replaced by empty functions by hand) and the
fork (MPI_T), also together with the parcel log of EvaHPX (ITT). All 63 runs ended normally. In four check runs (16 localities) every
`MPI_Isend` has its completion, and `evahpx-merge` matched all 13402 parcels to their send and receive. In the long runs (about 150000 sends) at most
one send per run has none.

Median of 1000 broadcasts in microseconds (iterations 101 to 1000, median of 3 runs), MPI log only, no parcel log:

| hierarchical broadcast | no tool | tool |
|---|---|---|
| 8 B, stock Open MPI (PMPI) | 39 | 41 |
| 8 B, fork (MPI_T) | 39 | 43 |
| 64 KiB, stock Open MPI (PMPI) | 125 | 125 |
| 64 KiB, fork (MPI_T) | 122 | 126 |

The flat 64 KiB broadcast varies by more than 10 % between runs without a tool, so it gives no overhead. Not tested: HPX on several nodes.

### 3.4 Not done yet

Measured overhead of the new events (WP-H), PVARs/CVARs
(WP-D/F), request lifetime events (WP-C), the measurement tool itself (WP-G), `btl uct` for ob1,
cross-node clock offset. The `make check` run of the whole fork after WP-A was not repeated;
only the tests listed above ran with the WP-A changes.

## 4. Reproducing

```bash
# on the cluster, sources in ~/edumpi_t/src/code-ompi_edumpi_t
sbatch cluster/dev_build.sbatch dev          # incremental debug build -> install/dev-dbg
sbatch cluster/test_pml_events.sbatch dev    # builds and runs mpi_t_event_pml_p2p and the probe
sbatch cluster/util_check.sbatch dev         # test/util check
sbatch cluster/test_coll_events.sbatch dev   # WP-B test in several modes (2 nodes x 2 ranks)
```

The probe `tests/mpit_ob1_probe.c` registers every event whose name starts with a prefix
(default `ompi.pml_ob1_`; `ompi.pml_` for the new ones) and prints one line per event.
