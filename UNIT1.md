# Unit I: Introduction to Database Systems

### 1.1 View of Data — Three Levels of Abstraction

A **view of data** is how data is organised, stored, and accessed in a DBMS. Three abstraction levels exist to hide complexity from users.

| Level | Description | Who Uses It |
|---|---|---|
| **Physical Level** | How data is actually stored (files, indexes, storage formats) | System internals |
| **Logical Level** | What data is stored and the relationships between it | DBAs, Designers |
| **View Level** | Portion of the database visible to a specific user | End users |

**Key benefit:** Abstraction levels maintain **data independence** and **security**.

> Example: A lecturer sees only student grades, not personal details (View Level).

---

### 1.2 Purpose of Database Systems

Databases overcome problems of traditional **file-processing systems**:

1. **Data Redundancy Reduction** — Centralised storage avoids duplicate files
2. **Data Consistency** — Updates are reflected everywhere
3. **Data Sharing** — Multiple users/applications can access simultaneously
4. **Data Integrity** — Rules ensure accurate and valid data
5. **Data Security** — Access control protects sensitive info
6. **Backup and Recovery** — Mechanisms to recover after failures

---

### 1.3 History of Database Systems

| Era | Model | Notes |
|---|---|---|
| 1950s–60s | File Systems | Each app had its own files; caused redundancy |
| 1960s | Hierarchical (IBM IMS) | Tree structure; each record has one parent |
| 1970s | Network (CODASYL) | Records can have multiple parents |
| 1970s–present | **Relational (Codd)** | Tables; uses SQL; flexible querying |
| Modern | OO, NoSQL, Cloud | Distributed, document, key-value, graph DBs |

---

### 1.4 Database-System Applications

- **Banking** — accounts, transactions, loans
- **Airlines** — reservations, scheduling, ticketing
- **Universities** — student records, course registration, grades
- **E-commerce** — products, orders, customers, payments
- **Healthcare** — patient records, appointments
- **Telecommunications** — billing, network usage

---

### 1.5 Database Languages

| Language | Purpose | Commands |
|---|---|---|
| **DDL** – Data Definition Language | Define/modify DB structure | `CREATE`, `ALTER`, `DROP` |
| **DML** – Data Manipulation Language | Manipulate data | `INSERT`, `UPDATE`, `DELETE`, `SELECT` |
| **DCL** – Data Control Language | Access control | `GRANT`, `REVOKE` |
| **TCL** – Transaction Control Language | Manage transactions | `COMMIT`, `ROLLBACK` |

```sql
-- DDL Example
CREATE TABLE Student (
  ID INT,
  Name VARCHAR(50)
);

-- DML Example
SELECT * FROM Student;
```

---

### 1.6 Database Design — Major Stages

1. **Conceptual Design** — ER models; entities, relationships (Student, Course, Enrollment)
2. **Logical Design** — Convert ER model to relational tables
3. **Physical Design** — Indexing, storage structures, access methods

Good design ensures: data integrity, efficient queries, minimal redundancy.

---

### 1.7 Database Engine

Core service responsible for storing, processing, and securing data.

**Functions:**
- **Data Storage** — Handles storage on disk
- **Query Processing** — Processes and retrieves data
- **Transaction Management** — Enforces ACID properties
- **Concurrency Control** — Multiple users without conflicts

**Examples:** InnoDB (MySQL), PostgreSQL Engine, Oracle DB Engine

---

### 1.8 Database and Application Architecture

| Architecture | Description | Example |
|---|---|---|
| 1-Tier | DB and app on same system | MS Access |
| 2-Tier | App communicates directly with DB server | Client app + SQL Server |
| **3-Tier** | Presentation + Application + Database layers | Web Browser → Web Server → DB |

3-Tier benefits: Scalability, Security, Better performance.

---

### 1.9 Database Users and Administrators

| Role | Responsibility |
|---|---|
| **DBA** | Security, backup/recovery, performance tuning, user management |
| **Application Programmers** | Build apps that interact with DB |
| **Sophisticated Users** | Write complex SQL queries |
| **Specialized Users** | Build specialised DB apps (CAD, AI) |
| **End Users** | Use applications (bank customers, students) |

---