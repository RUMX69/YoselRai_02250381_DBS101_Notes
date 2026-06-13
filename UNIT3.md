# Unit III: Introduction to SQL

### 3.1 Overview of SQL

**SQL (Structured Query Language)** — standard language for interacting with relational databases.

Categories: DDL (structure), DML (data), DQL (querying)

```sql
SELECT * FROM Student;                       -- Retrieve all
SELECT Name, Age FROM Student;               -- Specific columns
INSERT INTO Student VALUES (1, 'John', 20); -- Insert
```

---

### 3.2 SQL Data Definition (DDL)

```sql
-- Create a table
CREATE TABLE Student (
  StudentID INT PRIMARY KEY,
  Name VARCHAR(50),
  Age INT
);

-- Add a column
ALTER TABLE Student ADD Email VARCHAR(100);

-- Delete a table
DROP TABLE Student;

-- Create with foreign key
CREATE TABLE Course (
  CourseID INT PRIMARY KEY,
  StudentID INT,
  FOREIGN KEY (StudentID) REFERENCES Student(StudentID)
);
```

---

### 3.3 Basic Structure of SQL Queries

Clauses: `SELECT`, `FROM`, `WHERE`, `ORDER BY`, `GROUP BY`, `HAVING`

```sql
SELECT Name FROM Student;                      -- Simple
SELECT Name FROM Student WHERE Age > 18;       -- With condition
SELECT Name FROM Student ORDER BY Age DESC;    -- Sorted
SELECT Age, COUNT(*) FROM Student GROUP BY Age; -- Grouped
```

---

### 3.4 Additional Basic Operations

```sql
-- AND
SELECT * FROM Student WHERE Age > 18 AND Name = 'John';

-- LIKE (pattern matching)
SELECT * FROM Student WHERE Name LIKE 'A%';

-- BETWEEN (range)
SELECT * FROM Student WHERE Age BETWEEN 18 AND 25;

-- IN (set membership)
SELECT * FROM Student WHERE Age IN (18, 20, 22);
```

---

### 3.5 Set Operations

| Operation | Description |
|---|---|
| `UNION` | Combines results, removes duplicates |
| `UNION ALL` | Combines results, keeps duplicates |
| `INTERSECT` | Returns common rows |
| `EXCEPT` | Rows in first query but not second |

```sql
SELECT Name FROM Student UNION SELECT Name FROM Teacher;
SELECT Name FROM Student INTERSECT SELECT Name FROM Alumni;
SELECT Name FROM Student EXCEPT SELECT Name FROM Alumni;
```

---

### 3.6 Null Values

`NULL` = missing or unknown data (≠ zero or empty string)

```sql
SELECT * FROM Student WHERE Age IS NULL;      -- Has NULL
SELECT * FROM Student WHERE Age IS NOT NULL;  -- Not NULL
UPDATE Student SET Age = NULL WHERE StudentID = 2;
```

> NULL values affect comparisons and aggregate functions — always handle explicitly.

---

### 3.7 Aggregate Functions

| Function | Purpose |
|---|---|
| `COUNT(*)` | Count rows |
| `SUM(col)` | Sum of values |
| `AVG(col)` | Average |
| `MAX(col)` | Maximum value |
| `MIN(col)` | Minimum value |

```sql
SELECT COUNT(*) FROM Student;
SELECT AVG(Age) FROM Student;

SELECT Age, COUNT(*)
FROM Student
GROUP BY Age
HAVING COUNT(*) > 2;  -- Filter after grouping
```

---

### 3.8 Nested Subqueries

```sql
-- Compare with aggregate
SELECT Name FROM Student
WHERE Age > (SELECT AVG(Age) FROM Student);

-- IN with subquery
SELECT Name FROM Student
WHERE StudentID IN (SELECT StudentID FROM Course);

-- Correlated subquery
SELECT Name FROM Student S
WHERE Age > (
  SELECT AVG(Age) FROM Student WHERE StudentID = S.StudentID
);
```

---

### 3.9 Modification of the Database

```sql
-- INSERT
INSERT INTO Student (StudentID, Name, Age) VALUES (1, 'John', 20);

-- UPDATE
UPDATE Student SET Age = 21 WHERE StudentID = 1;

-- DELETE
DELETE FROM Student WHERE StudentID = 3;
```

---
