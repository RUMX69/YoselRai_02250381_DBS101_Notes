## Unit VII: Transactions, Concurrency Control and Recovery Systems

### What is a Transaction?

A **transaction** is a logical unit of work made up of multiple database operations that must execute as a whole — either all succeed or none take effect.

> Example: A bank transfer from Account A to B requires two steps — debit A and credit B. If either step fails, both must roll back to keep the data consistent.

---

### 7.1 Simple Transaction Models

In simple models, transactions are short, independent, and execute one after another (sequentially).

**Characteristics:**
- Each transaction is an atomic unit
- No concurrency — only one transaction at a time
- On failure, restart from the beginning

**Limitations:** Poor performance in multi-user environments; not suitable for modern databases where many users access data simultaneously.

---

### 7.2 ACID Properties

ACID properties guarantee reliable transaction processing. (Also covered in Unit 2 — important enough to revisit here in depth.)

| Property | Meaning | How It's Achieved |
|---|---|---|
| **Atomicity** | All operations succeed or none do | Logs with before-images for undo |
| **Consistency** | DB moves from one valid state to another | Constraints, triggers |
| **Isolation** | Concurrent transactions appear to run serially | Locks, timestamps, MVCC |
| **Durability** | Committed changes survive crashes | Write to stable storage before commit |

---

### 7.3 Transaction Isolation Levels

Running multiple transactions concurrently can cause problems if not controlled properly.

#### Problems to Prevent

| Problem | Description | Example |
|---|---|---|
| **Dirty Read** | Reading uncommitted data that may later roll back | T1 reads T2's uncommitted update |
| **Non-repeatable Read** | Same query returns different results within one transaction | Row value changes between two reads |
| **Phantom Read** | New rows appear or disappear between reads | Extra rows show up due to another transaction's insert |

#### Isolation Levels (Weakest → Strongest)

| Level | Dirty Read | Non-repeatable Read | Phantom Read | Performance |
|---|---|---|---|---|
| **READ UNCOMMITTED** | ✓ Possible | ✓ Possible | ✓ Possible | Fastest |
| **READ COMMITTED** | ✗ Prevented | ✓ Possible | ✓ Possible | Fast |
| **REPEATABLE READ** | ✗ Prevented | ✗ Prevented | ✓ Possible | Moderate |
| **SERIALIZABLE** | ✗ Prevented | ✗ Prevented | ✗ Prevented | Slowest |

> **Default in most DBMS:** READ COMMITTED. Higher isolation = safer data but lower concurrency.

---

### 7.4 Serializability

A **schedule** is the order in which operations from concurrent transactions execute. A schedule is **serializable** if its outcome equals some serial (one-at-a-time) execution of those transactions.

**Why it matters:** Serializability guarantees database consistency even when multiple transactions run at the same time.

#### Conflict Rules

Two operations **conflict** if they:
- Access the same data item, AND
- At least one of them is a **write**

| Operations | Conflict? |
|---|---|
| Read–Read | ✗ No |
| Read–Write | ✓ Yes |
| Write–Read | ✓ Yes |
| Write–Write | ✓ Yes |

#### Checking Serializability — Precedence Graph

1. Create a node for each transaction
2. Draw an edge T1 → T2 if T1's operation conflicts with and precedes T2's
3. **No cycle = conflict serializable ✓**
4. **Cycle = not serializable ✗**

---

### 7.5 Lock-Based Protocols

Locks control access to data items so transactions don't interfere with each other.

#### Lock Types

| Lock | Allows | Compatibility |
|---|---|---|
| **Shared (S)** | Read only | Multiple transactions can hold S locks simultaneously |
| **Exclusive (X)** | Read + Write | Only one transaction; no other S or X allowed |

#### Two-Phase Locking (2PL)

The most common locking protocol. Has two strict phases:

```
Phase 1 – Growing:   Acquire locks freely. Cannot release any lock.
Phase 2 – Shrinking: Release locks. Cannot acquire any new lock.
```

**Strict 2PL:** Hold all exclusive (X) locks until the transaction commits. This prevents **cascading rollbacks** where one abort forces others to also abort.

> 2PL guarantees conflict serializability but can lead to deadlocks.

---

### 7.6 Deadlock Handling

A **deadlock** occurs when two or more transactions each hold a lock the other needs, and both are waiting forever.

```
T1 holds lock on A, waiting for B
T2 holds lock on B, waiting for A
→ Neither can proceed = Deadlock
```

#### Prevention (Stop Deadlocks Before They Happen)

| Scheme | Rule | Who Gets Aborted |
|---|---|---|
| **Wait-Die** | Older transaction waits; younger transaction aborts (dies) | Younger |
| **Wound-Wait** | Older transaction aborts (wounds) younger; younger waits for older | Younger |

Both schemes use timestamps — older = higher priority.

#### Detection + Recovery (Allow Deadlocks, Then Fix)

**Wait-for graph:**
- Node = transaction
- Edge T1 → T2 means T1 is waiting for a lock held by T2
- A **cycle** in the graph = deadlock detected

**Recovery steps:**
1. Choose a **victim** (typically: youngest, least work done, or fewest locks held)
2. **Abort** the victim transaction
3. **Rollback** its changes
4. **Restart** it later

---

### 7.7 Concurrency Control Mechanisms

Different strategies exist beyond simple locking.

| Mechanism | How It Works | Deadlocks? | Best For |
|---|---|---|---|
| **Lock-based (2PL)** | Acquire locks before accessing data | Yes | General purpose |
| **Timestamp Ordering** | Older transactions get priority; younger abort on conflict | No | Low conflict environments |
| **Optimistic (OCC)** | Execute freely, validate before commit, abort on conflict | No | Very low conflict workloads |
| **MVCC** | Keep multiple versions of data; readers don't block writers | Rare | Read-heavy workloads |

#### MVCC — Multi-Version Concurrency Control

Each write creates a **new version** of the data rather than overwriting. Readers see a consistent snapshot without needing locks. Writers create new versions without blocking readers.

> **Used by:** PostgreSQL, Oracle, MySQL InnoDB

---

### 7.8 Recovery Algorithms

When a system crashes, the DBMS must restore the database to a consistent state.

#### Write-Ahead Logging (WAL)

The fundamental rule of recovery: **log the change before applying it to disk.**

Log record types:
```
<START T>                          → transaction T has begun
<COMMIT T>                         → transaction T committed
<ABORT T>                          → transaction T aborted
<UPDATE T, X, old_value, new_value> → T updated item X
```

#### Recovery Protocols

| Protocol | Undo Needed | Redo Needed | Description |
|---|---|---|---|
| **Deferred Update** | No | Yes | Updates written to DB only at commit |
| **Immediate Update** | Yes | Yes | Updates written before commit is possible |
| **Shadow Paging** | No | No | Two page tables maintained; no log needed |

#### ARIES — Industry Standard ⭐

Used by IBM DB2, SQL Server, and others. Handles recovery in three phases:

```
Phase 1 – Analysis:
  → Scan log forward from last checkpoint
  → Identify which transactions were active at crash
  → Identify dirty (unwritten) pages

Phase 2 – Redo:
  → Scan log forward
  → Redo ALL updates (even uncommitted) to restore pre-crash state

Phase 3 – Undo:
  → Scan log backward
  → Undo changes from all transactions that were NOT committed
```

**Checkpoint:** A periodic snapshot written to the log. Reduces how far back the DBMS needs to scan during recovery — makes recovery faster.

---

### 7.10 Remote Backup Systems

A **remote backup** is a geographically separate copy of the database used for disaster recovery (fire, flood, hardware failure, etc.).

#### Standby Types

| Type | Failover Time | Data Loss Risk |
|---|---|---|
| **Cold Standby** | Hours | None (fully synced) |
| **Warm Standby** | Minutes | Small |
| **Hot Standby** | Seconds | Minimal |

Hot standby is always running and nearly in sync — best for critical systems but most expensive.

#### Log Shipping

Logs from the primary DB are sent to the backup site to keep it up to date.

| Method | Durability | Speed |
|---|---|---|
| **Synchronous** | No data loss — backup confirms before primary commits | Slower |
| **Asynchronous** | Possible small data loss — backup receives logs with delay | Faster |

#### Key Recovery Metrics

| Metric | Full Name | Meaning |
|---|---|---|
| **RTO** | Recovery Time Objective | Maximum acceptable time for the system to be unavailable |
| **RPO** | Recovery Point Objective | Maximum acceptable amount of data that can be lost |

> Lower RTO and RPO = more resilient system, but higher cost.

---

### Unit VII Summary

| Concept | Key Point |
|---|---|
| **Transaction** | All-or-nothing unit of work |
| **ACID** | Atomicity, Consistency, Isolation, Durability |
| **Simple Model** | Sequential, no concurrency; poor performance |
| **Isolation Levels** | READ UNCOMMITTED → READ COMMITTED → REPEATABLE READ → SERIALIZABLE |
| **Serializability** | Concurrent execution must equal some serial order |
| **2PL** | Growing phase (acquire) then shrinking phase (release) |
| **Deadlock** | Circular wait; prevent with Wait-Die/Wound-Wait or detect via wait-for graph |
| **MVCC** | Multiple data versions; readers never block writers |
| **WAL** | Log the change before writing it to disk |
| **ARIES** | Analysis → Redo → Undo recovery standard |
| **RTO / RPO** | Recovery time and data loss objectives for backup systems |

---