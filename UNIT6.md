# Unit VI: Indexing and Query Processing

### 6.1 Basic Concepts of Indexing

**Indexing** = a separate structure storing key values + pointers to actual records to speed up data retrieval.

**Why indexing:**
- Reduces search time (O(n) → O(log n))
- Minimises disk I/O
- Improves SELECT query performance

```
Without index: scan every row
With index:
  Name Index        Table
  Karma → Row 2     ID | Name  | Age
  Pema  → Row 3      1 | Sonam | 20
  Sonam → Row 1      2 | Karma | 21
```

**Index stores:** Search key + Pointer to actual data

---

### 6.2 Indexing Structures

#### Single-Level Index
Simple list of keys with pointers.
```
10 → Block1
20 → Block2
```
Limitation: Inefficient for large databases.

#### Multi-Level Index
Index on top of another index — reduces search space.

#### B-Tree

- Self-balancing tree; nodes sorted in inorder traversal
- A node can have more than 2 children
- Height = `log_M(N)` where M = order, N = number of nodes
- Height adjusts automatically on update
- **Rules:** All leaf nodes at same level; no empty sub-trees above leaves

#### B+ Tree ⭐ (Most Important)

```
Internal nodes: keys only
Leaf nodes: actual data pointers + linked together

Internal: [20 | 40]
          /    |    \
[10|15] [25|30] [45|50]  ← leaf nodes (linked list)
```

**Advantages:**
- Fast search: O(log n)
- Supports **range queries** (because leaves are linked)
- Efficient disk access

> **Most DBMS (MySQL, Oracle, PostgreSQL) use B+ Tree indexing.**

**B-Tree vs B+ Tree:**

| Feature | B-Tree | B+ Tree |
|---|---|---|
| Data pointers | All nodes | Leaf nodes only |
| Range queries | Less efficient | Efficient (linked leaves) |
| Space | Less efficient | More efficient for sequential access |

---

### 6.3 Ordered and Unordered Indices

| Feature | Ordered Index | Unordered Index (Heap) |
|---|---|---|
| Storage | Sorted by key | Random order |
| Search Speed | Fast | Slow |
| Insert Speed | Slower (maintain order) | Fast |
| Range Queries | Efficient | Inefficient |

---

### 6.4 Indexing of Temporal and Spatial Data

**Temporal Data Indexing:**
- Time-based data (e.g., salary history, patient records)
- Structure: `Date → Record`
- Used for time-based queries and historical analysis

**Spatial Data Indexing:**
- Location/geometry data (maps, GPS)
- Uses specialised structures:
  - **R-trees** — index spatial data by bounding rectangles
  - **Quad-trees** — divide space into quadrants recursively

---

### 6.5 Indexing for Search

| Search Type | Example | Supported by Index? |
|---|---|---|
| **Exact Match** | `WHERE Name = 'Sonam'` | ✓ |
| **Range Query** | `WHERE Age > 20` | ✓ (B+ Tree) |
| **Pattern Matching** | `WHERE Name LIKE 'S%'` | ✓ (prefix) |

**Performance:**
- Without index: O(n) — linear scan
- With index: O(log n) — tree traversal

> ⚠️ Too many indexes slow down `INSERT`, `UPDATE`, `DELETE` because indexes must be updated too.

---

### 6.6 Query Processing and Optimization

**Query Processing** = converting SQL into an efficient execution plan and retrieving results.

#### Steps in Query Processing

```
SQL Query
    ↓
Parsing (syntax + schema check)
    ↓
Translation to Relational Algebra
    ↓
Optimization (choose best plan)
    ↓
Execution (return results)
```

**Example:**
```sql
SELECT name, age FROM Student WHERE age > 20;
```

1. **Parse:** Check syntax, verify `Student` table and `name`, `age` columns exist
2. **Translate:** `PROJECT_{name,age}(SELECT_{age>20}(Student))`
3. **Optimize:** Full scan vs index on age — choose based on table size
4. **Execute:** Return matching rows

---

#### 6.6.1 Measures of Query Cost

**Query cost** primarily measured by:
- **Disk I/O operations** (most important — slowest)
- CPU time
- Memory usage

> Minimising disk access = faster query.

---

#### 6.6.2 Evaluation of Expressions

```sql
-- Simple scan + filter
SELECT * FROM Student WHERE Age > 20;
-- Steps: Read table → Apply filter → Return result

-- Join evaluation
SELECT * FROM A JOIN B ON A.id = B.id;
-- Steps: Read A → Read B → Match rows on condition
```

---

#### 6.6.3 Choice of Evaluation Plans

**Join strategies:**

| Strategy | How it works | Best when |
|---|---|---|
| **Nested Loop Join** | Compare each row of A with every row of B | Small tables |
| **Hash Join** | Build hash table on one table, probe with other | Large tables, equality joins |
| **Sort-Merge Join** | Sort both tables, then merge | Pre-sorted data, large tables |

The **Query Optimizer** automatically selects the plan with lowest cost.

---

### Unit VI Summary

| Concept | Key Point |
|---|---|
| Indexing | Improves retrieval speed from O(n) to O(log n) |
| B+ Tree | Most widely used; supports range queries via linked leaves |
| Ordered Index | Efficient search and range queries |
| Unordered Index | Fast inserts, slow search |
| Query Processing | SQL → Parse → Translate → Optimize → Execute |
| Query Optimization | Selects lowest-cost execution plan |
| Join Strategies | Nested Loop, Hash Join, Sort-Merge Join |

---

## 📝 Quick Reference — SQL Cheat Sheet

```sql
-- DDL
CREATE TABLE t (id INT PRIMARY KEY, name VARCHAR(50));
ALTER TABLE t ADD col INT;
DROP TABLE t;

-- DML
INSERT INTO t VALUES (1, 'Alice');
UPDATE t SET name = 'Bob' WHERE id = 1;
DELETE FROM t WHERE id = 1;

-- DQL
SELECT * FROM t WHERE col > 5;
SELECT col, COUNT(*) FROM t GROUP BY col HAVING COUNT(*) > 2;
SELECT * FROM t ORDER BY col DESC;

-- Joins
SELECT * FROM A INNER JOIN B ON A.id = B.id;
SELECT * FROM A LEFT JOIN B ON A.id = B.id;

-- Set Operations
SELECT col FROM A UNION SELECT col FROM B;
SELECT col FROM A INTERSECT SELECT col FROM B;

-- Subquery
SELECT * FROM t WHERE id IN (SELECT id FROM other);

-- Index
CREATE INDEX idx ON t(name);
DROP INDEX idx;

-- View
CREATE VIEW v AS SELECT id, name FROM t WHERE col > 0;
DROP VIEW v;

-- Transaction
BEGIN; UPDATE ...; COMMIT;  -- or ROLLBACK;

-- Access Control
GRANT SELECT ON t TO user1;
REVOKE INSERT ON t FROM user1;
```

---