# Unit IV: Intermediate and Advanced SQL

> *(Unit 4 PDFs not in provided zip — content below is based on module syllabus)*

### 4.1 Join Expressions

```sql
-- INNER JOIN
SELECT * FROM Student s INNER JOIN Enrollment e ON s.StudentID = e.StudentID;

-- LEFT JOIN (all students, even those not enrolled)
SELECT * FROM Student s LEFT JOIN Enrollment e ON s.StudentID = e.StudentID;

-- NATURAL JOIN (auto-match common column names)
SELECT * FROM Student NATURAL JOIN Enrollment;
```

| Join Type | Returns |
|---|---|
| `INNER JOIN` | Matching rows in both tables |
| `LEFT JOIN` | All from left + matching from right |
| `RIGHT JOIN` | All from right + matching from left |
| `FULL JOIN` | All rows from both tables |
| `CROSS JOIN` | Cartesian product |

---

### 4.2 Views

A **view** is a virtual table based on a SELECT query. It doesn't store data itself.

```sql
-- Create a view
CREATE VIEW StudentView AS
SELECT StudentID, Name FROM Student WHERE Age > 18;

-- Use view
SELECT * FROM StudentView;

-- Drop view
DROP VIEW StudentView;
```

**Benefits:** Security (hide columns), Simplify complex queries, Logical data independence.

---

### 4.3 Transactions

A **transaction** is a sequence of operations treated as a single unit.

```sql
BEGIN;
  UPDATE Account SET Balance = Balance - 500 WHERE ID = 1;
  UPDATE Account SET Balance = Balance + 500 WHERE ID = 2;
COMMIT;  -- or ROLLBACK; to undo
```

---

### 4.4 Integrity Constraints

```sql
CREATE TABLE Student (
  StudentID INT PRIMARY KEY,           -- Primary key
  Name VARCHAR(50) NOT NULL,           -- Not null
  Age INT CHECK (Age >= 0),            -- Check constraint
  Email VARCHAR(100) UNIQUE,           -- Unique
  DeptID INT REFERENCES Dept(DeptID)  -- Foreign key
);
```

---

### 4.5 SQL Data Types

| Type | Description |
|---|---|
| `INT`, `BIGINT` | Integers |
| `VARCHAR(n)` | Variable-length string |
| `CHAR(n)` | Fixed-length string |
| `DATE`, `TIMESTAMP` | Date and time |
| `DECIMAL(p,s)` | Exact numeric |
| `BOOLEAN` | True/False |

---

### 4.6 Index Definition in SQL

```sql
-- Create index
CREATE INDEX idx_name ON Student(Name);

-- Create unique index
CREATE UNIQUE INDEX idx_email ON Student(Email);

-- Drop index
DROP INDEX idx_name;
```

---

### 4.7 Authorization

```sql
-- Grant privileges
GRANT SELECT, INSERT ON Student TO username;

-- Grant all on a view
GRANT SELECT ON StudentView TO public;

-- Revoke privileges
REVOKE INSERT ON Student FROM username;
```

**Privilege types:** `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `ALL`

---

### 4.9 Functions and Stored Procedures

```sql
-- Stored procedure (PostgreSQL syntax)
CREATE OR REPLACE FUNCTION get_student(p_id INT)
RETURNS TABLE(name VARCHAR, age INT) AS $$
BEGIN
  RETURN QUERY SELECT Name, Age FROM Student WHERE StudentID = p_id;
END;
$$ LANGUAGE plpgsql;
```

---

### 4.10 Triggers

```sql
-- Trigger fires after insert on Student
CREATE TRIGGER after_student_insert
AFTER INSERT ON Student
FOR EACH ROW
EXECUTE FUNCTION log_insert();
```

---