# A Technical Guide to Core Database Concepts

## Abstract

Modern database systems form the backbone of almost every software
application. Understanding foundational concepts such as ACID
guarantees, CAP theorem, indexing, locking, isolation levels, and query
operations is essential for designing scalable, consistent, and
high-performance systems.\
This paper provides a comprehensive technical overview of fundamental
database principles, their internal mechanisms, and real-world
implications.

## 1. Introduction

Databases store, manage, and retrieve structured or semi-structured data
efficiently. Over decades, databases have evolved from simple file
systems to advanced transactional and distributed systems.\
To design, maintain, and optimize such systems, engineers must
understand the theoretical and architectural foundations that govern
database behavior.

This paper explores the essential concepts that define relational and
distributed database systems.

## 2. ACID Properties

ACID stands for **Atomicity, Consistency, Isolation, Durability**. These
properties ensure **reliable transaction processing**.

### 2.1 Atomicity

A transaction must be **all or nothing**.\
If any part fails, the whole transaction rolls back.

### 2.2 Consistency

A transaction must transform the database from one **valid state** to
another valid state, following all constraints.

### 2.3 Isolation

Concurrent transactions must appear as if executed **serially**.

### 2.4 Durability

Once a transaction is committed, its data must persist even if: - server
crashes - power failure occurs - OS restarts

## 3. CAP Theorem

CAP theorem applies to **distributed systems**, particularly NoSQL
databases.

A distributed system can provide only 2 out of 3 guarantees:

-   **Consistency (C)**
-   **Availability (A)**
-   **Partition Tolerance (P)**

### CP Systems

Consistency + Partition Tolerance\
Examples: MongoDB (configurable), HBase

### AP Systems

Availability + Partition Tolerance\
Examples: Cassandra, DynamoDB

## 4. Joins in SQL

Joins combine rows from multiple tables based on related columns.

### INNER JOIN

``` sql
SELECT * FROM orders o
INNER JOIN customers c ON o.customer_id = c.id;
```

### LEFT JOIN

``` sql
SELECT * FROM customers c
LEFT JOIN orders o ON c.id = o.customer_id;
```

### FULL OUTER JOIN

``` sql
SELECT * FROM a
FULL OUTER JOIN b ON a.id = b.id;
```

## 5. Aggregations & Filters

``` sql
SELECT department, AVG(salary)
FROM employees
WHERE status = 'active'
GROUP BY department
HAVING AVG(salary) > 50000;
```

## 6. Normalization

### 1NF

No repeating groups, atomic values.

### 2NF

No partial dependency on composite key.

### 3NF

No transitive dependencies.

## 7. Indexes

Indexes improve query performance.

### Example

``` sql
CREATE INDEX idx_users_email ON users(email);
```

## 8. Transactions

``` sql
BEGIN;
UPDATE accounts SET balance = balance - 1000 WHERE id = 1;
UPDATE accounts SET balance = balance + 1000 WHERE id = 2;
COMMIT;
```

## 9. Locking Mechanism

### Types of Locks

-   Shared Lock
-   Exclusive Lock
-   Row-level Lock
-   Table-level Lock

## 10. Database Isolation Levels

  Level              Prevents                       Allows
  ------------------ ------------------------------ ----------------------
  Read Uncommitted   Nothing                        Dirty reads
  Read Committed     Dirty reads                    Non-repeatable reads
  Repeatable Read    Dirty + Non-repeatable reads   Phantom reads
  Serializable       All anomalies                  None

## 11. Triggers

``` sql
CREATE OR REPLACE FUNCTION log_update()
RETURNS trigger AS $$
BEGIN
    INSERT INTO audit_log(table_name, changed_at)
    VALUES ('users', NOW());
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER users_update_trigger
AFTER UPDATE ON users
FOR EACH ROW
EXECUTE FUNCTION log_update();
```

## 12. Conclusion

Understanding foundational database concepts is essential for writing
optimized queries, designing scalable architectures, and ensuring data
integrity.
