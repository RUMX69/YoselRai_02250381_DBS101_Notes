# Unit II: Database Design

### 2.1 Overview of the Design Process

**Stages:**
1. **Requirements Collection and Analysis** — Identify user data needs, business rules, relationships, consult stakeholders
2. **Conceptual Design** — ER model, independent of DBMS → outputs an ER Diagram
3. **Logical Design** — Convert to relational schema (tables, PKs, FKs, normalisation)
4. **Physical Design** — Storage structures, indexes, access paths, performance optimisation

---

### 2.2 Relational Modelling — Key Concepts

| Term | Definition | Example |
|---|---|---|
| **Relation** | A table with rows and columns | Student table |
| **Tuple** | A single row | `(101, Sonam, IT)` |
| **Attribute** | A column | `StudentID`, `Name`, `Major` |
| **Domain** | Set of allowed values for an attribute | Age: integers 0–120 |

**Properties of Relations:**
- Order of rows does not matter
- Each row must be unique
- Attribute values must be **atomic**
- Each attribute has a domain

---

### 2.3 The Entity-Relationship (ER) Model

Used for **conceptual database design**. Represents real-world structure.

**Components:**

| Component | Description | Example |
|---|---|---|
| **Entity** | Real-world object | Student, Course, Instructor |
| **Entity Set** | Collection of similar entities | All students in a university |
| **Attribute** | Properties of an entity | StudentID, Name, Age |
| **Relationship** | Association between entities | Student *enrols in* Course |

---

### 2.4 Complex Attributes

| Type | Description | Example |
|---|---|---|
| **Simple** | Cannot be divided | Age |
| **Composite** | Divided into components | Address → Street, City, Country |
| **Multivalued** | Multiple values for one entity | Phone = {12345, 67890} |
| **Derived** | Derived from another attribute | Age derived from DateOfBirth |

---

### 2.5 Mapping Cardinalities

| Type | Description | Example |
|---|---|---|
| **1:1** | Each entity in A relates to one in B | Person ↔ Passport |
| **1:N** | One entity relates to many | Department → Employees |
| **N:1** | Many entities relate to one | Students → Department |
| **M:N** | Many relate to many | Students ↔ Courses |

---

### 2.6 Primary Key

**Primary Key** uniquely identifies each record.
- Unique, cannot be NULL, minimal

| Key Type | Description | Example |
|---|---|---|
| **Candidate Key** | Possible unique identifiers | StudentID, Email |
| **Composite Key** | PK made of multiple attributes | (StudentID, CourseID) |

---

### 2.7 Removing Redundant Attributes

**Redundancy** problems: inconsistency, update anomalies, storage waste.

```
❌ Bad Design:
Student(StudentID, Name, Department, DeptLocation)
→ DeptLocation repeated for every student in same dept

✅ Good Design:
Department(DeptID, DeptLocation)
Student(StudentID, Name, DeptID)
```

---

### 2.8 Reducing ER Diagrams to Relational Schemas

| ER Element | Relational Mapping |
|---|---|
| Entity | → Table |
| Relationship | → Table or Foreign Key |
| Multivalued Attribute | → Separate Table |
| Weak Entity | → Include owner's PK |

---

### 2.9 Extended ER Features (EER)

| Feature | Description | Example |
|---|---|---|
| **Specialisation** | Superclass divided into subclasses | Employee → Manager, Engineer |
| **Generalisation** | Multiple entities combined into superclass | Car + Truck → Vehicle |
| **Inheritance** | Subclasses inherit superclass attributes | Manager inherits ID, Name |
| **Categories (Union)** | Entity belonging to multiple sets | Owner: Person OR Company |

---

### 2.10 ER Design Issues

1. **Entity vs Attribute** — Phone could be an attribute, or an entity if multiple phones
2. **Entity vs Relationship** — Enrolment is a relationship between Student and Course
3. **Binary vs Ternary** — Binary: Student–Course; Ternary: Supplier–Part–Project

---

### 2.11 Alternative Notations

| Notation | Use |
|---|---|
| **UML Class Diagrams** | Software engineering (classes, attributes, inheritance) |
| **Crow's Foot Notation** | Cardinality using symbols: `1 ——< many` |
| **ORM** | Focus on roles played by objects in relationships |

---

### 2.12 Other Aspects of Database Design

- **Integrity Constraints** — PK, FK, Domain constraints
- **Normalisation** — Reduce redundancy (1NF, 2NF, 3NF, BCNF)
- **Performance Optimisation** — Indexing, partitioning, query optimisation
- **Security** — Access control, encryption, user privileges

---

### 2.13 ACID Properties

| Property | Description | Example |
|---|---|---|
| **Atomicity** | Transaction completes fully or not at all | Bank transfer: both debit and credit succeed, or both rollback |
| **Consistency** | DB moves from one valid state to another | Total balance remains correct |
| **Isolation** | Transactions don't interfere with each other | Two users updating same record simultaneously don't corrupt data |
| **Durability** | Committed changes are permanent even after failure | Data persists after system crash |

---