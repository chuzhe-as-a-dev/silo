# Silo Codebase Guide

A guide for readers of ["Speedy Transactions in Multicore In-Memory Databases"](https://dl.acm.org/doi/pdf/10.1145/2517349.2522713) (Tu et al., SOSP 2013) who want to understand the implementation and make changes to it—for example, replacing or modifying the concurrency control algorithm.

---

## Table of Contents

1. [High-Level Architecture](#high-level-architecture)
2. [Directory Layout](#directory-layout)
3. [Build System](#build-system)
4. [Paper Concepts → Code Mapping](#paper-concepts--code-mapping)
5. [Core Subsystems](#core-subsystems)
   - [Transaction Lifecycle](#transaction-lifecycle)
   - [OCC Commit Protocol](#occ-commit-protocol)
   - [TID Assignment (Proto2)](#tid-assignment-proto2)
   - [Epoch System (Ticker)](#epoch-system-ticker)
   - [Tuples and Version Chains](#tuples-and-version-chains)
   - [Index Structure (Masstree / B-tree)](#index-structure-masstree--b-tree)
   - [Garbage Collection (RCU)](#garbage-collection-rcu)
   - [Logging and Persistence](#logging-and-persistence)
6. [Benchmark Infrastructure](#benchmark-infrastructure)
7. [Key Configuration Knobs](#key-configuration-knobs)
8. [Guide: Changing the Concurrency Control Algorithm](#guide-changing-the-concurrency-control-algorithm)

---

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      Benchmark Layer                        │
│  (TPC-C, YCSB, Queue, Bid, etc.)                           │
│  benchmarks/tpcc.cc, ycsb.cc, ...                           │
├────────────────────────┬────────────────────────────────────┤
│   abstract_db          │   abstract_ordered_index           │
│   (DB interface)       │   (Index interface)                │
├────────────────────────┼────────────────────────────────────┤
│   ndb_wrapper          │   ndb_ordered_index                │
│   (Silo DB impl)       │   (Silo index impl)               │
├────────────────────────┴────────────────────────────────────┤
│              Transactional B-tree Layer                      │
│  txn_btree.h  →  base_txn_btree.h  →  typed_txn_btree.h    │
├─────────────────────────────────────────────────────────────┤
│              Transaction / OCC Protocol                      │
│  txn.h (interface)  →  txn_impl.h (generic commit)          │
│  txn_proto2_impl.h (Silo's TID scheme, epochs, snapshots)   │
├─────────────────────────────────────────────────────────────┤
│              Record Layer                                    │
│  tuple.h (dbtuple: versioned records, locking, MVCC chain)  │
├──────────────┬──────────────────────────────────────────────┤
│  Index       │  Infrastructure                              │
│  masstree/   │  ticker.h (epochs), rcu.h (GC),              │
│  btree.h     │  allocator.h, core.h, spinlock.h, ...        │
└──────────────┴──────────────────────────────────────────────┘
```

Benchmarks interact with the database through the `abstract_db` / `abstract_ordered_index` interface. The `ndb_wrapper` adapts Silo's template-heavy internals to this interface. The transaction layer implements the OCC protocol from the paper. The tuple layer provides versioned records. The index layer provides concurrent ordered key-value storage. Infrastructure provides epochs, GC, NUMA-aware allocation, and hardware primitives.

---

## Directory Layout

```
silo/
├── Makefile                    # Build system (see Build System section)
├── config/                     # Per-mode compile-time config headers
│   ├── config-perf.h           # Production mode (empty—defaults are fine)
│   ├── config-backoff.h        # Enables exponential backoff experiments
│   ├── config-factor-gc.h      # Isolates GC impact for factor analysis
│   ├── config-factor-gc-nowriteinplace.h
│   ├── config-factor-fake-compression.h
│   └── config-sandbox.h        # Sandbox/testing mode
│
├── benchmarks/                 # Benchmark implementations
│   ├── abstract_db.h           # DB interface benchmarks program against
│   ├── abstract_ordered_index.h# Index interface
│   ├── ndb_wrapper.h/impl.h    # Silo's implementation of abstract_db
│   ├── kvdb_wrapper.h/impl.h   # Simple in-memory KV (baseline)
│   ├── bench.h / bench.cc      # Benchmark runner framework
│   ├── dbtest.cc               # main() — parses CLI, selects benchmark
│   ├── tpcc.cc / tpcc.h        # TPC-C benchmark
│   ├── ycsb.cc                 # YCSB benchmark
│   ├── queue.cc                # Queue (producer-consumer) benchmark
│   ├── bid.cc                  # Auction/bidding benchmark
│   ├── encstress.cc            # Record encoding stress test
│   ├── runner.py / plotter.py  # Experiment automation scripts
│   └── results/                # Result storage
│
├── new-benchmarks/             # Newer, template-based benchmark framework
│   ├── ndb_database.h          # Template-based DB wrapper
│   └── tpcc.cc / bench.cc      # Reimplemented benchmarks
│
├── record/                     # Record encoding/serialization
│   ├── encoder.h               # Schema-aware record encoding
│   ├── serializer.h            # Serialization helpers
│   ├── cursor.h                # Record field cursor
│   └── inline_str.h            # Fixed-size inline string type
│
├── masstree/                   # Masstree submodule (git submodule)
│
├── scripts/                    # Test runner scripts
│   ├── tester.py
│   └── tester.sh
│
│ ── Core Transaction Files ──
├── txn.h                       # Transaction base class, read/write sets
├── txn_impl.h                  # Generic OCC commit protocol
├── txn_proto2_impl.h / .cc     # Silo-specific protocol (TID, epochs, GC)
├── txn_btree.h / .cc           # Transactional B-tree (thin wrapper)
├── base_txn_btree.h            # Core txn B-tree implementation
├── typed_txn_btree.h           # Type-safe txn B-tree layer
├── tuple.h / .cc               # dbtuple: versioned record with locking
│
│ ── Index Files ──
├── btree_choice.h              # Compile-time switch: Masstree vs built-in
├── masstree_btree.h            # Masstree adapter for Silo
├── btree.h / btree.cc          # Built-in B-tree (alternative to Masstree)
├── btree_impl.h                # Built-in B-tree implementation details
│
│ ── Epoch & GC Files ──
├── ticker.h / .cc              # Global epoch ticker (daemon thread)
├── rcu.h / .cc                 # Epoch-based RCU for safe memory reclamation
├── pxqueue.h                   # Per-thread deferred deletion queue
│
│ ── Infrastructure Files ──
├── core.h / .cc                # Per-core ID management, percore<T> storage
├── allocator.h / .cc           # NUMA-aware memory allocator
├── macros.h                    # NMAXCORES, CACHELINE_SIZE, invariants
├── amd64.h                     # x86-64 intrinsics (pause, rdtsc)
├── spinlock.h                  # CAS-based spinlock
├── spinbarrier.h               # Spin barrier for thread coordination
├── lockguard.h                 # RAII lock guard
├── counter.h / .cc             # Performance event counters
├── util.h                      # fast_random, timer, aligned containers
├── varkey.h                    # Variable-length key type
├── str_arena.h                 # Per-transaction string arena allocator
├── prefetch.h                  # Cache prefetch utilities
├── scopedperf.hh               # Optional perf counter framework
├── varint.h / .cc              # Variable-length integer encoding (for logs)
├── circbuf.h                   # Circular buffer
├── marked_ptr.h                # Tagged pointer utility
├── imstring.h                  # Immutable string
├── ndb_type_traits.h           # Type traits compatibility
├── small_vector.h              # Hybrid stack/heap vector
├── static_vector.h             # Fixed-capacity stack vector
├── small_unordered_map.h       # Hybrid small hash map
├── static_unordered_map.h      # Fixed-capacity hash map
└── ownership_checker.h         # Debug-mode lock ownership tracking
```

---

## Build System

The Makefile supports multiple build configurations through `MODE` and various flags:

```bash
# Default build (Masstree, jemalloc, perf mode)
make -j dbtest

# Explicit options
make MODE=perf MASSTREE=1 USE_MALLOC_MODE=1 -j dbtest
```

### Key Makefile variables

| Variable | Values | Default | Effect |
|----------|--------|---------|--------|
| `MODE` | `perf`, `backoff`, `factor-gc`, `factor-gc-nowriteinplace`, `factor-fake-compression`, `sandbox` | `perf` | Selects `config/config-<MODE>.h` |
| `MASSTREE` | `0`, `1` | `1` | B-tree implementation: Masstree (1) or built-in (0) |
| `USE_MALLOC_MODE` | `0`-`3` | `1` | Allocator: 0=libc, 1=jemalloc, 2=tcmalloc, 3=flow |
| `DEBUG` | `0`, `1` | `0` | Enables `-g`, disables optimizations |
| `CHECK_INVARIANTS` | `0`, `1` | `0` | Runtime assertion checks |
| `ENABLE_EVENT_COUNTERS` | `0`, `1` | `0` | Performance event counter infrastructure |

### Build output

Output goes to `out-<mode>.masstree/` (or `out-<mode>/` without Masstree). The main binary is `dbtest`; the newer framework produces `newdbtest`.

### Running benchmarks

```bash
# TPC-C with 4 warehouses, 4 threads, 30 seconds
./out-perf.masstree/benchmarks/dbtest \
    --bench tpcc --scale-factor 4 --num-threads 4 --runtime 30

# YCSB with 1M keys, 80% read / 20% write
./out-perf.masstree/benchmarks/dbtest \
    --bench ycsb --scale-factor 1000000 --num-threads 8

# With persistence
./out-perf.masstree/benchmarks/dbtest \
    --bench tpcc --scale-factor 4 --num-threads 4 \
    --logfile /tmp/silo.log --log-compress
```

Key CLI flags: `--bench`, `--scale-factor`, `--num-threads`, `--runtime`, `--pin-cpus`, `--numa-memory`, `--parallel-loading`, `--retry-aborted-transactions`, `--disable-gc`, `--disable-snapshots`, `--verbose`.

---

## Paper Concepts → Code Mapping

This table maps key concepts from the paper to their implementation locations:

| Paper Concept | Primary File(s) | Key Type/Function |
|---------------|-----------------|-------------------|
| **OCC read phase** | `txn_impl.h`, `base_txn_btree.h` | `do_tuple_read()`, `do_search()` |
| **OCC validation phase** | `txn_impl.h` | `commit()` — read set + absent set validation loop |
| **OCC write phase** | `txn_impl.h` | `commit()` — write loop after validation |
| **TID word (§3.1)** | `tuple.h` | `dbtuple::version` (type `tid_t`) |
| **TID generation (§4)** | `txn_proto2_impl.h` | `gen_commit_tid()` |
| **TID bit layout** | `txn_proto2_impl.h` | `MakeTid(core, num, epoch)` — `[epoch:30][numid:24][coreid:10]` |
| **Lock in TID word (§3.1)** | `tuple.h` | `dbtuple::locked` bit in `version_t` header |
| **Epochs (§5)** | `ticker.h` | `ticker` class, `ticker::s_instance` |
| **Epoch advancement** | `ticker.h` | `tickerloop()` — daemon thread, 40ms tick |
| **Epoch-based GC (§5)** | `rcu.h`, `txn_proto2_impl.h` | `scoped_rcu_region`, `on_dbtuple_spill()` |
| **Read-only snapshots (§5)** | `txn_proto2_impl.h` | `ComputeReadOnlyTid()`, `TXN_FLAG_READ_ONLY` |
| **Masstree index** | `masstree_btree.h`, `masstree/` | `mbtree` (adapter), Masstree submodule |
| **Absent set / phantoms (§3.2)** | `txn.h` | `absent_set` (node→version map), `do_node_read()` |
| **Record versions** | `tuple.h` | `dbtuple::next` (version chain), `write_record_at()` |
| **In-place update optimization** | `tuple.h` | `write_record_at()` — tries in-place if size fits |
| **Persistence / logging** | `txn_proto2_impl.h` | `on_tid_finish()`, `txn_logger` |

---

## Core Subsystems

### Transaction Lifecycle

A transaction goes through these states (`txn.h`):

```
TXN_EMBRYO → TXN_ACTIVE → TXN_COMMITTED  or  TXN_ABRT
```

The lifecycle from the benchmark's perspective (`abstract_db` interface):

```cpp
void *txn = db->new_txn(flags, arena, buf, hint);  // → EMBRYO → ACTIVE
try {
    index->get(txn, key, value);              // reads → read set
    index->put(txn, key, new_value);          // writes → write set
    index->insert(txn, key, value);           // tentative insert
    index->scan(txn, lo, &hi, callback);      // range read → absent set
    index->remove(txn, key);                  // logical delete

    bool ok = db->commit_txn(txn);            // → OCC protocol → COMMITTED or ABRT
} catch (abstract_db::abstract_abort_exception &) {
    db->abort_txn(txn);                       // → ABRT
}
```

**Internally**, `ndb_wrapper` / `ndb_ordered_index` casts the opaque `void *txn` into a typed `transaction<Traits>` object and delegates to `txn_btree` methods, which in turn call methods on the `transaction` and the underlying concurrent B-tree.

### Key data structures inside a transaction (`txn.h`)

- **`read_set`**: vector of `(dbtuple*, tid_read)` pairs — every record read during the transaction, along with the TID it was read at.
- **`write_set`**: vector of `(dbtuple*, key, value, writer, btree, is_insert)` — every record to be written at commit.
- **`absent_set`**: map of `(btree_node* → version)` — B-tree leaf node versions observed during scans, used to detect phantom inserts.

### OCC Commit Protocol

The commit protocol is implemented in `txn_impl.h` in the `commit()` method. It follows the paper's three-phase OCC design:

**Phase 1 — Lock acquisition (write set)**
```
Sort write_set entries by dbtuple pointer address (prevents deadlocks).
For each entry: acquire the tuple's spinlock via dbtuple::lock().
```

**Phase 2 — TID generation + read validation**
```
Generate commit TID via proto2's gen_commit_tid().

For each entry in read_set:
    If the tuple is also in write_set → skip (we hold the lock).
    Otherwise: check tuple->stable_is_latest_version(tid_read).
    If version changed → ABORT.

For each entry in absent_set:
    Check that the B-tree node's version hasn't changed.
    If changed → ABORT (phantom detected).
```

**Phase 3 — Write phase + unlock**
```
For each entry in write_set:
    If insert: set tuple->version = commit_tid (was MAX_TID while tentative).
    If update: call tuple->write_record_at(commit_tid, value, writer).
        - Tries in-place overwrite if value fits.
        - Otherwise creates spill record (new version in chain).
    If delete: write null, enqueue for deferred B-tree node removal.

Unlock all tuples (in any order — validation already passed).
```

**Abort reasons** are tracked for debugging:
`ABORT_REASON_UNSTABLE_READ`, `ABORT_REASON_FUTURE_TID_READ`, `ABORT_REASON_WRITE_NODE_INTERFERENCE`, `ABORT_REASON_READ_NODE_INTEREFERENCE`, `ABORT_REASON_NODE_SCAN_READ_VERSION_CHANGED`, `ABORT_REASON_INSERT_NODE_INTERFERENCE`, etc.

### TID Assignment (Proto2)

Defined in `txn_proto2_impl.h`. The TID embeds three fields:

```
Bit 63      Bit 34     Bit 10     Bit 0
 ┌──────────┬──────────┬──────────┐
 │ epoch:30 │ numid:24 │ coreid:10│
 └──────────┴──────────┴──────────┘
```

- **`coreid`** (10 bits): physical core ID (up to 512 cores via `NMAXCORES`).
- **`numid`** (24 bits): per-core monotonic sequence number within an epoch.
- **`epoch`** (30 bits): global epoch from the ticker.

The `gen_commit_tid()` algorithm (paper §4):

```
1. Start with last_commit_tid for this core.
2. If epoch changed, reset to (new_epoch, 0, my_core).
3. Take max over all TIDs in the read set.
4. Take max over all TIDs in the write set (excluding tentative inserts).
5. Increment numid by 1.
6. Set coreid = my_core_id.
7. Save as this core's last_commit_tid.
```

This ensures: (a) per-core monotonicity, (b) causal ordering (commit TID > all read TIDs), and (c) no global synchronization—each core assigns TIDs independently.

### Epoch System (Ticker)

Defined in `ticker.h`. A singleton background daemon thread (`ticker::s_instance`) advances a global epoch counter every 40ms (1ms in debug mode).

```
tickerloop():
    every 40ms:
        bump current_tick_
        for each core:
            if core hasn't advanced to new tick yet:
                acquire core's lock, advance it
        set last_tick_inclusive_ = previous tick
```

Each worker thread holds a `ticker::guard` (RAII) during transaction execution. The guard:
1. Increments the per-core depth counter.
2. On first entry (depth 0→1), locks the per-core tickinfo and reads the current epoch.
3. On exit (depth 1→0), unlocks.

The ticker daemon waits until all cores have released their lock for a given tick before declaring it complete (`last_tick_inclusive_`). This is the mechanism the paper describes for determining when all transactions from a given epoch have finished—enabling safe GC and consistent snapshots.

### Tuples and Version Chains

Defined in `tuple.h`. The `dbtuple` struct is the versioned record:

```
┌─────────────────────────────────────────┐
│ version_t header (32 bits):             │
│   [locked:1][deleting:1][write_intent:1]│
│   [modifying:1][latest:1][version:27]   │
├─────────────────────────────────────────┤
│ tid_t version    — commit TID           │
│ dbtuple *next    — older version chain  │
│ size_t size      — actual value size    │
│ size_t alloc_size— allocated capacity   │
│ uint8_t value_start[0] — inline value   │
└─────────────────────────────────────────┘
```

- **Locking**: CAS-based spinlock on the `locked` bit. `lock()` spins with `nop_pause()`. The 27-bit `version` counter increments on each unlock to prevent ABA problems.
- **Version chain**: `next` points to the previous version. `record_at(tid)` traverses the chain to find the version visible at a given snapshot TID.
- **In-place overwrite**: `write_record_at()` overwrites the value in place if the new value fits in `alloc_size` and both old and new TIDs fall within the same read-only epoch window. Otherwise it allocates a new tuple and chains it.
- **Reads**: `stable_read()` reads the value while checking the `write_intent` and `modifying` bits to detect concurrent writes, retrying as needed.

### Index Structure (Masstree / B-tree)

Selected at compile time via `btree_choice.h`:
- **`NDB_MASSTREE=1`** (default): Uses the Masstree library (`masstree/` submodule) via the `masstree_btree.h` adapter. Masstree is a highly concurrent trie-like B-tree optimized for string keys with version-based optimistic concurrency on tree nodes.
- **`NDB_MASSTREE=0`**: Uses the built-in `btree.h` / `btree_impl.h` implementation.

The transactional layer wraps the raw index through:
```
txn_btree<Transaction>        (txn_btree.h — thin convenience wrapper)
  └→ base_txn_btree           (base_txn_btree.h — core search/put/scan logic)
       └→ concurrent_btree    (masstree_btree.h or btree.h — lock-free index)
```

`base_txn_btree` is where searches record entries in the transaction's read set (`do_tuple_read`) and absent set (`do_node_read`), and where puts perform tentative inserts or add to the write set (`do_tree_put`).

The `insert_if_absent` operation on the raw B-tree is atomic and returns the node version before and after insertion—this is used to update the absent set and detect phantom conflicts.

### Garbage Collection (RCU)

Defined in `rcu.h` / `rcu.cc`. Silo uses epoch-based reclamation:

- **`scoped_rcu_region`**: RAII guard marking a thread as being in an RCU critical section. Nestable (depth-counted).
- **Deferred deletion**: When a tuple is spilled (version chain grows) or logically deleted, it is enqueued in a per-thread `px_queue` tagged with the current read-only epoch tick.
- **Reclamation**: When the global epoch advances past a threshold and all threads have exited their critical sections for old epochs, queued deletions become safe to execute.
- **Memory allocation**: `rcu` also manages per-thread arenas for efficient allocation.

The integration point in the transaction protocol:
- `on_dbtuple_spill(tuple_ahead, old_tuple)`: enqueues old version for GC.
- `on_logical_delete(tuple, key, btree)`: enqueues the tuple and its B-tree entry for deferred removal.

### Logging and Persistence

Implemented in `txn_proto2_impl.h` (`on_tid_finish`). When persistence is enabled:

1. After commit, the transaction serializes its write set into a per-core log buffer.
2. Log entries contain: commit TID, number of writes, and for each write the key and value delta.
3. Buffers are pushed to the logger when full or when an epoch boundary is crossed.
4. The logger writes to disk with optional LZ4 compression and fsync.
5. Epoch-level sync (`do_txn_epoch_sync`) ensures all log entries for completed epochs are persisted before proceeding.

---

## Benchmark Infrastructure

### Framework (`benchmarks/bench.h`, `bench.cc`)

The benchmark framework defines three base classes:

- **`bench_loader`**: Populates tables with initial data. Runs in parallel if `--parallel-loading` is set. Each loader runs in its own RCU region.
- **`bench_worker`**: Executes transactions in a loop. Each worker thread selects transactions based on a frequency-weighted random distribution (e.g., TPC-C: 45% New-Order, 43% Payment, etc.).
- **`bench_runner`**: Orchestrates loading and running. Creates loaders and workers, manages barriers, collects statistics.

The main entry point (`dbtest.cc`) parses CLI arguments, instantiates the selected database backend (`ndb-proto2` by default), and creates the appropriate `bench_runner`.

### DB backends

| `--db-type` | Implementation | Description |
|-------------|---------------|-------------|
| `ndb-proto2` | `ndb_wrapper<transaction_proto2>` | Silo's full OCC protocol (default) |
| `ndb-proto1` | `ndb_wrapper<transaction_proto1>` | Earlier protocol variant |
| `kvdb` | `kvdb_wrapper` | Simple concurrent KV store (no CC) |
| `kvdb-st` | `kvdb_wrapper` (single-threaded) | Single-threaded baseline |

### Benchmark implementations

| Benchmark | File | Description |
|-----------|------|-------------|
| **TPC-C** | `tpcc.cc` | Full TPC-C with 5 transaction types, 9+ tables, secondary indexes. Highly complex. |
| **YCSB** | `ycsb.cc` | Configurable read/write/RMW/scan mix over a single table. Simple, high-contention. |
| **Queue** | `queue.cc` | Producer-consumer queue. Tests ordering and deferred deletion. |
| **Bid** | `bid.cc` | Auction system. Multi-table, conditional writes. |
| **Encstress** | `encstress.cc` | Read-only record encoding stress test. Minimal. |

### Output format

With `--verbose`, stderr shows detailed metrics. Stdout emits a single machine-parseable line:

```
<throughput> <persist_throughput> <avg_latency_ms> <avg_persist_latency_ms> <abort_rate>
```

---

## Key Configuration Knobs

### Compile-time (`macros.h`, `config/*.h`, Makefile)

| Define | Effect |
|--------|--------|
| `NDB_MASSTREE` | Selects Masstree (1) or built-in B-tree (0) |
| `NMAXCORES` | Maximum supported cores (default 512) |
| `CACHELINE_SIZE` | Cache line size (default 64) |
| `CHECK_INVARIANTS` | Enables `INVARIANT()` assertions |
| `ENABLE_EVENT_COUNTERS` | Enables `event_counter` / `event_avg_counter` |
| `DISABLE_OVERWRITE_IN_PLACE` | Forces spill on every write (for factor analysis) |
| `PROTO2_CAN_DISABLE_GC` | Makes GC disableable at runtime |
| `PROTO2_CAN_DISABLE_SNAPSHOTS` | Makes snapshots disableable at runtime |
| `TUPLE_LOCK_OWNERSHIP_CHECKING` | Debug: asserts lock owner |
| `USE_SMALL_CONTAINER_OPT` | Uses `small_vector` / `small_unordered_map` for read/write sets |

### Runtime (CLI flags)

| Flag | Effect |
|------|--------|
| `--num-threads N` | Number of worker threads |
| `--scale-factor F` | Workload scale (warehouses for TPC-C, keys for YCSB) |
| `--runtime S` | Benchmark duration in seconds (default 30) |
| `--pin-cpus` | Pin threads to cores |
| `--numa-memory SIZE` | NUMA-aware allocation (e.g., `64G`) |
| `--disable-gc` | Disables epoch-based GC |
| `--disable-snapshots` | Disables read-only snapshots |
| `--retry-aborted-transactions` | Auto-retry on abort |
| `--backoff-aborted-transactions` | Exponential backoff on retry |
| `--txn-flags HEX` | Protocol-specific flags (e.g., 0x1 for read-only) |

---

## Guide: Changing the Concurrency Control Algorithm

If you want to replace Silo's OCC with a different concurrency control protocol (e.g., 2PL, MVCC with a different validation scheme, or a hybrid), here's what you need to know:

### What to change

**1. The protocol implementation (`txn_proto2_impl.h` / `.cc`)**

This is the primary file. It defines `transaction_proto2` which extends the generic `transaction` base. The protocol-specific methods you need to replace or modify:

- **`gen_commit_tid()`** — TID assignment algorithm. For 2PL you'd replace this with a global counter or logical clock. For MVCC, you might use a different timestamp scheme.
- **`can_read_tid()`** — Determines if a transaction is allowed to read a record with a given TID. Controls visibility.
- **`can_overwrite_record_tid()`** — Determines if an in-place overwrite is safe (snapshot boundary check).
- **`on_tid_finish()`** — Post-commit hook for logging. Rewrite if your log format changes.
- **`on_dbtuple_spill()` / `on_logical_delete()`** — GC integration. Modify if your version management differs.

**2. The generic commit protocol (`txn_impl.h`)**

The `commit()` method implements the OCC phases. If you're replacing OCC entirely:
- **Lock acquisition**: Currently sorts write set by pointer and acquires tuple locks. For 2PL, you'd acquire locks during execution instead.
- **Validation**: Currently checks read set TIDs and absent set versions. For 2PL, this phase disappears. For SSI, you'd add a different anti-dependency check.
- **Write phase**: Currently writes at commit time. For 2PL, writes happen during execution.

**3. The tuple format (`tuple.h`)**

The `dbtuple` header packs locking and versioning bits. If your protocol needs different metadata (e.g., reader counts, writer timestamps, read timestamps for SSN), you'll modify the `version_t` bitfield and the `lock()`/`unlock()` methods.

**4. The transaction base class (`txn.h`)**

Defines read_set, write_set, and absent_set. If your protocol tracks different information per read/write (e.g., lock handles for 2PL, or read timestamps for SSI), modify `read_record_t` and `write_record_t`.

### What you can likely leave alone

- **Index layer** (`masstree_btree.h`, `btree.h`): The B-tree provides lock-free reads with version validation. Most CC algorithms can use this as-is since it's orthogonal to the transaction protocol.
- **Benchmark layer** (`benchmarks/*.cc`): Benchmarks use the `abstract_db` interface and don't know about the CC protocol.
- **`ndb_wrapper`**: Acts as an adapter. May need minor changes if your protocol has different transaction construction or if hint handling changes.
- **Infrastructure** (`ticker.h`, `rcu.h`, `allocator.h`, `core.h`): The epoch system and GC are general mechanisms. Unless your protocol changes the epoch semantics, these remain useful.
- **Record layer** (`record/`): Encoding/decoding is independent of CC.

### Template architecture to be aware of

Silo uses C++ templates extensively for zero-overhead abstraction:

```cpp
// The Protocol template parameter threads through the entire stack:
transaction_proto2                     // concrete protocol
  : public transaction<transaction_proto2, ...>  // CRTP pattern
      : public transaction_base        // non-template base

txn_btree<transaction_proto2>          // transactional index
  → base_txn_btree<transaction_proto2> // core logic

ndb_wrapper<transaction_proto2>        // DB interface adapter
```

To add a new protocol, you'd define `transaction_proto3 : public transaction<transaction_proto3, Traits>` implementing the required protocol hooks, then instantiate `ndb_wrapper<transaction_proto3>` in `dbtest.cc`.

### The protocol hooks your new class must implement

Looking at how `transaction_proto2` is called from the generic `transaction<>` (CRTP dispatch):

| Method | Called from | Purpose |
|--------|-----------|---------|
| `gen_commit_tid(write_set)` | `commit()` | Assign TID to committing transaction |
| `can_read_tid(tid)` | `do_tuple_read()` | Check if record at TID is visible |
| `can_overwrite_record_tid(old, new)` | `commit()` write phase | Safe to overwrite in place? |
| `on_tid_finish(commit_tid)` | `commit()` epilogue | Logging hook |
| `on_dbtuple_spill(head, rest)` | `commit()` write phase | Enqueue old version for GC |
| `on_logical_delete(tuple, key, btree)` | `commit()` write phase | Enqueue logical delete for GC |
| `snapshot_tid()` | `do_tuple_read()` | TID for snapshot reads (read-only txns) |
| Thread init/cleanup | `thread_init()` / `thread_end()` | Per-thread protocol state setup |

### Step-by-step recipe

1. Copy `txn_proto2_impl.h` to `txn_proto3_impl.h`.
2. Rename `transaction_proto2` → `transaction_proto3`.
3. Implement your CC algorithm's logic in the protocol hooks above.
4. If your protocol changes when locks are acquired (e.g., 2PL acquires during execution), modify `txn_impl.h`'s `commit()` and the read/write paths in `base_txn_btree.h`.
5. If your protocol needs different per-record metadata, modify `tuple.h`.
6. In `dbtest.cc`, add a new `--db-type` option that instantiates `ndb_wrapper<transaction_proto3>`.
7. Run `make -j dbtest` and test with YCSB first (simplest benchmark), then TPC-C.
