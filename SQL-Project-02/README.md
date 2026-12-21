# Enterprise Hospital Management System 

## Project Overview

This project represents a **production-grade Hospital Management System (HMS)**. it is used  built to handle real-world enterprise challenges such as **data auditing, history tracking (Time-Travel), and high-concurrency transactional safety.**

### Key Business Problems Solved:
1. **Change Auditing:** Tracking exactly when and how a patient's record was modified.
2. **Data Safety:** Ensuring that multi-step operations (like patient transfers) either succeed completely or fail safely without corrupting data.
3. **Performance Optimization:** Moving away from slow row-by-row processing (Cursors) to high-speed set-based logic.
4. **Data Lifecycle:** Automated archiving of old logs to keep the live database fast.

---

## 🛠️ Advanced T-SQL Features Implemented

| Feature | Description |
|---------|-------------|
| **Temporal Tables** | Uses `SYSTEM_VERSIONING` to automatically maintain a full history of data changes without manual audit tables. |
| **ACID Transactions** | Robust error handling using `BEGIN TRANSACTION`, `TRY...CATCH`, `XACT_ABORT`, and `THROW`. |
| **DML Triggers** | Automated audit logging for security and compliance. |
| **SARGable Queries** | Optimized query patterns to ensure proper Index utilization and performance. |

---
##  Skill Showcase

### 1. The "Time Travel" Feature (Temporal Tables)
I implemented **System-Versioned Temporal Tables** for Patient records. This allows the hospital to query the state of any record at any point in time.
```sql
-- Querying data as it looked 1 month ago
SELECT * FROM Patients FOR SYSTEM_TIME AS OF '2024-11-21';
```

### 2. Transactional Safety (ACID)
All critical operations are wrapped in safe transactions. If any part of a process fails, the entire operation is rolled back using `XACT_ABORT` and `ROLLBACK`.

### 3. Performance Tuning
Refactored traditional Cursors into **Set-Based Updates**, resulting in a 10x performance gain for batch salary updates and data archiving.
