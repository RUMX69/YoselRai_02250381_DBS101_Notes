# Unit V: Relational Database Design

### 5.1 Features of Good Relational Designs

**Main goals:**
- **Minimal redundancy** — same fact stored only once
- **No anomalies:**
  - *Update anomaly* — same fact must change in many rows
  - *Insertion anomaly* — can't insert a fact without inserting unrelated fact
  - *Deletion anomaly* — deleting one fact accidentally removes another
- **Lossless-join decomposition** — decomposed tables can be rejoined to get original
- **Dependency preservation** — constraints enforceable without joins

```
Bad: Student(StudentID, StudentName, DepartmentName, DepartmentOffice)
     → DeptOffice repeats for every student in same dept

Good: Student(StudentID, StudentName, DeptID)
      Department(DeptID, DepartmentName, DepartmentOffice)
```

---

### 5.2 Decomposition Using Functional Dependencies

**Decomposition** = splitting a relation into smaller relations.

**Two key properties:**

| Property | Description |
|---|---|
| **Lossless-join** | Joining decomposed tables gives exactly the original (no spurious rows) |
| **Dependency preservation** | FDs of original schema still checkable on decomposed relations |

**Condition for lossless join:**
The common attributes `R1 ∩ R2` must functionally determine all attributes of R1 or R2.

```
R(A, B, C) with FD: A → B
Decompose into R1(A, B) and R2(A, C)
✓ Lossless: A (common) determines all of R1
✓ Dependency preserved: A → B still holds in R1
```

---

### 5.3 Normal Forms

**Normalisation** = converting relations into better-structured forms to reduce redundancy.

#### Problems without normalisation (example):

| StudentID | StudentName | DeptName | DeptOffice |
|---|---|---|---|
| S1 | Sonam | CSE | Block A |
| S2 | Karma | CSE | Block A |
| S3 | Pema | ECE | Block B |

- **Update anomaly**: changing CSE office requires updating multiple rows
- **Insertion anomaly**: can't add a new dept with no students
- **Deletion anomaly**: deleting S3 loses ECE office info

---

#### 1NF – First Normal Form

**Rule:** Every attribute must contain **atomic (single, indivisible)** values. No repeating groups.

```
❌ NOT 1NF:
StudentID | Name  | PhoneNumbers
S1        | Sonam | 17111111, 17222222

✅ 1NF:
StudentID | Name  | PhoneNumber
S1        | Sonam | 17111111
S1        | Sonam | 17222222
```

---

#### 2NF – Second Normal Form

**Rule:** Must be in 1NF + **no partial dependency** (every non-prime attribute must depend on the *whole* candidate key).

```
❌ NOT 2NF:
ENROLLMENT(StudentID, CourseID, StudentName, CourseName, Grade)
Key = (StudentID, CourseID)

Partial dependencies:
  StudentID  → StudentName  (not full key)
  CourseID   → CourseName   (not full key)

✅ 2NF:
STUDENT(StudentID, StudentName)
COURSE(CourseID, CourseName)
ENROLLMENT(StudentID, CourseID, Grade)
```

> Note: If the primary key is a single attribute, 2NF is automatic once 1NF is achieved.

---

#### 3NF – Third Normal Form

**Rule:** Must be in 2NF + **no transitive dependency** (non-key attribute must not depend on another non-key attribute).

**Formal rule:** For every nontrivial FD `X → A`, either X is a superkey, or A is a prime attribute.

```
❌ NOT 3NF:
EMPLOYEE(EmpID, EmpName, DeptID, DeptName)
EmpID → DeptID → DeptName  (transitive!)

✅ 3NF:
EMPLOYEE(EmpID, EmpName, DeptID)
DEPARTMENT(DeptID, DeptName)
```

---

#### BCNF – Boyce-Codd Normal Form

**Rule:** Stronger than 3NF. For every nontrivial FD `X → Y`, X must be a **superkey**.

---

#### Normal Forms Summary

| Normal Form | Removes | Condition |
|---|---|---|
| **1NF** | Repeating groups, multivalued cells | Atomic values only |
| **2NF** | Partial dependencies | No non-prime attr depending on part of composite key |
| **3NF** | Transitive dependencies | No non-key attr depending on another non-key attr |
| **BCNF** | Stronger redundancy | Every determinant is a superkey |
| **4NF** | Multivalued dependency redundancy | No non-trivial MVDs unless LHS is superkey |
| **5NF** | Join dependency redundancy | Every join dependency implied by candidate keys |

---

### 5.4 Functional Dependency Theory

**Functional Dependency (FD):** If `X → Y`, then whenever two tuples agree on X, they agree on Y. ("X determines Y")

| Term | Description |
|---|---|
| **Determinant** | Left-hand side of FD |
| **Dependent** | Right-hand side of FD |
| **Trivial FD** | Y ⊆ X (e.g., AB → A) |
| **Superkey** | Set of attributes that uniquely identifies tuples |
| **Candidate Key** | Minimal superkey |

#### Armstrong's Axioms (Sound & Complete)

1. **Reflexivity:** If Y ⊆ X, then X → Y
2. **Augmentation:** If X → Y, then XZ → YZ
3. **Transitivity:** If X → Y and Y → Z, then X → Z

**Derived rules:**
- **Union:** X → Y and X → Z ⟹ X → YZ
- **Decomposition:** X → YZ ⟹ X → Y and X → Z

#### Attribute Closure (X⁺)

The closure of X is the set of all attributes determined by X. Used to:
- Test if X is a superkey
- Test if X → Y is implied by F
- Find candidate keys

#### Canonical Cover

A minimal equivalent set of FDs with:
- No extraneous attributes
- No redundant dependencies
- Single FD per left-hand side where possible

---

### 5.5 Decomposition Algorithms

#### BCNF Decomposition

If R violates BCNF because of `X → Y` (X not a superkey):
1. Decompose into `R1 = X ∪ Y` and `R2 = R - (Y - X)`
2. Repeat until all relations are in BCNF

✓ Lossless | ✗ May not preserve all dependencies

#### 3NF Synthesis

1. Compute canonical cover Fc
2. For each FD `X → Y` in Fc, create relation `X ∪ Y`
3. If no relation contains a candidate key, add one
4. Remove redundant relations

✓ Lossless ✓ Dependency-preserving ✓ All in 3NF

**BCNF vs 3NF:** BCNF gives stronger redundancy control; 3NF preferred when dependency preservation matters.

---

### 5.6 Multivalued Dependencies (MVD)

**MVD:** `X →→ Y` — attribute set X independently determines multiple values of Y.

```
Example: Student(Student, Hobby, Language)
If hobbies and languages are independent:
  Student →→ Hobby
  Student →→ Language
→ Causes redundancy even without problematic FDs
→ Resolve by decomposing into 4NF
```

---

### 5.7–5.8 More Normal Forms & 1NF Detail

- **5NF/PJNF:** Every nontrivial join dependency implied by candidate keys
- **DKNF:** Every constraint is a logical consequence of domain and key constraints (rarely achieved)
- **Practical focus:** 1NF, 2NF, 3NF, BCNF are essential; 4NF important for multivalued attributes

**Atomic domain:** Values treated as indivisible. Whether something is atomic depends on application context (e.g., full address may be atomic in one app, split in another).

---

### 5.9 Database Design Process

| Stage | Activities |
|---|---|
| **Requirements Analysis** | Users, transactions, business rules, constraints |
| **Conceptual Design** | ER diagrams, entities, relationships |
| **Logical Design** | Relational schema, attributes, keys, constraints |
| **Schema Refinement** | FDs, MVDs, normalisation |
| **Physical Design** | Indexes, storage, file organisation |
| **Security & Application** | Access control, views, transactions |

> Good design is **iterative** — designers move between stages as understanding improves.

---

### 5.10 Modelling Temporal Data

| Concept | Description | Example |
|---|---|---|
| **Valid time** | When a fact is true in the real world | Period a person lives at an address |
| **Transaction time** | When a fact is stored in DB | Useful for auditing |
| **Bitemporal** | Both valid time and transaction time stored | — |
| **Snapshot** | Value of data at a specific point in time | — |

**Common approach:**
```sql
EmployeeSalary(EmployeeID, Salary, StartDate, EndDate)
-- EndDate = far future or NULL for currently valid records
```

**Why it matters:** Historical tracking, auditing, legal compliance, answering "what was true on date X?"

---