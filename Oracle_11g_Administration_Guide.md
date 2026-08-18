# 🗄️ Oracle Database 11g Administration & Troubleshooting Guide

<div align="center">

![Oracle Database](https://img.shields.io/badge/Oracle-Database%2011g-red?style=for-the-badge&logo=oracle)
![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen?style=for-the-badge)
![Last Updated](https://img.shields.io/badge/Updated-2026--08--18-blue?style=for-the-badge)

</div>

## 📋 Table of Contents
1. [Oracle Database Fundamentals](#oracle-database-fundamentals)
2. [Installation and Configuration](#installation-and-configuration)
3. [Database Administration Basics](#database-administration-basics)
4. [Monitoring and Management](#monitoring-and-management)
5. [Common Problems and Solutions](#common-problems-and-solutions)
6. [Performance Tuning](#performance-tuning)
7. [Backup and Recovery](#backup-and-recovery)

---

## 🏗️ Oracle Database Fundamentals

### What is Oracle Database 11g?
Oracle Database 11g is an enterprise-grade relational database management system (RDBMS) that manages large amounts of data. Key features include:
- **ACID Compliance**: Ensures data integrity
- **Scalability**: Handles large datasets efficiently
- **Security**: Role-based access control and encryption
- **High Availability**: RAC (Real Application Clusters) and Data Guard

### Oracle Architecture Overview

```mermaid
graph TB
    Client["🖥️ Client Applications<br/>SQL*Plus, JDBC, ODBC"]
    Listener["🎧 Oracle Listener<br/>Port 1521"]
    Instance["⚙️ Oracle Instance<br/>Memory & Processes"]
    SGA["💾 SGA<br/>Shared Memory<br/>Buffer Cache<br/>Shared Pool<br/>Redo Log Buffer"]
    PGA["🔧 PGA<br/>Process Memory<br/>Sort Area<br/>Session Data"]
    Database["📁 Database Files<br/>Datafiles<br/>Redo Logs<br/>Control Files"]
    
    Client -->|Connect| Listener
    Listener -->|Route| Instance
    Instance -->|Memory| SGA
    Instance -->|Memory| PGA
    Instance -->|Read/Write| Database
    
    style Client fill:#e1f5ff
    style Listener fill:#fff3e0
    style Instance fill:#f3e5f5
    style SGA fill:#e8f5e9
    style PGA fill:#fce4ec
    style Database fill:#faf3e0
```

### Key Components
- **Instance**: Memory structures and background processes
- **Database**: Physical files (datafiles, controlfiles, redo logs)
- **Listener**: Network communication component
- **SGA (System Global Area)**: Shared memory region
- **PGA (Program Global Area)**: Process-specific memory

### Component Interaction Diagram

```
┌─────────────────────────────────────────────────────────┐
│                    ORACLE DATABASE                       │
├─────────────────────────────────────────────────────────┤
│                                                           │
│  ┌─────────────────────────────────────────────────────┐ │
│  │           ORACLE INSTANCE (Memory)                  │ │
│  │  ┌──────────────────────────────────────────────┐  │ │
│  │  │  System Global Area (SGA)                    │  │ │
│  │  │  • Database Buffer Cache                     │  │ │
│  │  │  • Shared Pool (Lib Cache, Dict Cache)       │  │ │
│  │  │  • Redo Log Buffer                           │  │ │
│  │  │  • Large Pool                                │  │ │
│  │  └──────────────────────────────────────────────┘  │ │
│  │  ┌──────────────────────────────────────────────┐  │ │
│  │  │  Background Processes                        │  │ │
│  │  │  • SMON (System Monitor)                      │  │ │
│  │  │  • PMON (Process Monitor)                     │  │ │
│  │  │  • DBWR (Database Writer)                     │  │ │
│  │  │  • LGWR (Log Writer)                          │  │ │
│  │  │  • CKPT (Checkpoint)                          │  │ │
│  │  └──────────────────────────────────────────────┘  │ │
│  └─────────────────────────────────────────────────────┘ │
│                          ↓                                │
│  ┌─────────────────────────────────────────────────────┐ │
│  │         DATABASE (Disk Storage)                     │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────┐ │ │
│  │  │  Datafiles   │  │  Redo Logs   │  │ Control  │ │ │
│  │  │  (.dbf)      │  │  (.log)      │  │ Files    │ │ │
│  │  └──────────────┘  └──────────────┘  └──────────┘ │ │
│  └─────────────────────────────────────────────────────┘ │
│                                                           │
└─────────────────────────────────────────────────────────┘
```

---

## 📦 Installation and Configuration

### Installation Workflow

```mermaid
graph LR
    A["1️⃣ Pre-Installation<br/>Checks"] --> B["2️⃣ Create User<br/>& Groups"]
    B --> C["3️⃣ Set Env<br/>Variables"]
    C --> D["4️⃣ Run OUI<br/>Installer"]
    D --> E["5️⃣ Run Post<br/>Scripts"]
    E --> F["6️⃣ Create<br/>Database"]
    
    style A fill:#bbdefb
    style B fill:#90caf9
    style C fill:#64b5f6
    style D fill:#42a5f5
    style E fill:#2196f3
    style F fill:#1976d2
```

### Step 1: Pre-Installation Checks
```bash
# Check OS version
uname -a

# Verify kernel parameters
cat /proc/sys/kernel/shmmax
cat /proc/sys/kernel/shmall

# Check available disk space
df -h

# Verify required packages
rpm -qa | grep -E "glibc|compat-libstdc"
```

### Step 2: Create Oracle User and Groups
```bash
# Create oracle user and groups
groupadd -g 1001 oinstall
groupadd -g 1002 dba
groupadd -g 1003 oper
useradd -u 1001 -g oinstall -G dba,oper oracle

# Set password
passwd oracle

# Create Oracle directories
mkdir -p /u01/app/oracle
mkdir -p /u01/app/oracle/product/11.2.0
chown -R oracle:oinstall /u01/app/oracle
chmod -R 755 /u01/app/oracle
```

### Step 3: Set Environment Variables
Create/edit `~/.bash_profile` for oracle user:
```bash
export ORACLE_BASE=/u01/app/oracle
export ORACLE_HOME=/u01/app/oracle/product/11.2.0
export ORACLE_SID=orcl
export PATH=$ORACLE_HOME/bin:$PATH
export LD_LIBRARY_PATH=$ORACLE_HOME/lib
```

### Step 4: Run Oracle Universal Installer
```bash
cd /path/to/installation/media
./runInstaller
```

Follow the GUI installer for:
- Oracle Home location
- Database type (Enterprise/Standard)
- Configuration options

### Step 5: Run Post-Installation Scripts
```bash
sudo $ORACLE_HOME/root.sh
sudo /u01/app/oracle/oraInventory/orainstRoot.sh
```

### Step 6: Create a Database
```bash
# Use Database Configuration Assistant
dbca

# Or manually:
sqlplus / as sysdba
SQL> CREATE DATABASE orcl;
```

---

## 🎛️ Database Administration Basics

### Database Lifecycle

```mermaid
graph TD
    A["💤 SHUTDOWN"] -->|STARTUP NOMOUNT| B["🔩 NOMOUNT<br/>Instance Started<br/>No DB Files Open"]
    B -->|ALTER DATABASE MOUNT| C["🔐 MOUNT<br/>Control File Open<br/>DB Files Not Open"]
    C -->|ALTER DATABASE OPEN| D["✅ OPEN<br/>Database Ready<br/>Users Connected"]
    D -->|SHUTDOWN| A
    
    style A fill:#ffcdd2
    style B fill:#ffe0b2
    style C fill:#fff9c4
    style D fill:#c8e6c9
```

### Starting and Stopping the Database

#### Starting the Database
```bash
# Connect to Oracle
sqlplus / as sysdba

# Start the database
SQL> STARTUP

# Or with specific options
SQL> STARTUP MOUNT;
SQL> ALTER DATABASE OPEN;
```

#### Stopping the Database
```bash
sqlplus / as sysdba

# Immediate shutdown
SQL> SHUTDOWN IMMEDIATE;

# Abort shutdown (emergency)
SQL> SHUTDOWN ABORT;

# Transactional shutdown (wait for transactions)
SQL> SHUTDOWN TRANSACTIONAL;
```

#### Using SRVCTL (Server Control) for RAC
```bash
# Start database
srvctl start database -d orcl

# Stop database
srvctl stop database -d orcl

# Check status
srvctl status database -d orcl
```

### Checking Database Status
```bash
sqlplus / as sysdba
SQL> SELECT STATUS FROM V$INSTANCE;
SQL> SELECT NAME, OPEN_CURSORS, DB_NAME FROM V$DATABASE;
SQL> SHOW PARAMETER db_name;
```

### Managing Tablespaces

#### Create Tablespace
```sql
CREATE TABLESPACE users
  DATAFILE '/u01/oradata/users.dbf' SIZE 1G
  EXTENT MANAGEMENT LOCAL
  SEGMENT SPACE MANAGEMENT AUTO;
```

#### View Tablespaces
```sql
SELECT TABLESPACE_NAME, STATUS, EXTENT_MANAGEMENT 
FROM DBA_TABLESPACES;
```

#### Add Datafile
```sql
ALTER TABLESPACE users 
  ADD DATAFILE '/u01/oradata/users02.dbf' SIZE 1G;
```

#### Resize Datafile
```sql
ALTER DATABASE DATAFILE '/u01/oradata/users.dbf' 
  RESIZE 2G;
```

### Managing Users

#### Create User
```sql
CREATE USER appuser IDENTIFIED BY password123
  DEFAULT TABLESPACE users
  QUOTA UNLIMITED ON users;
```

#### Grant Privileges
```sql
-- Grant basic privileges
GRANT CREATE SESSION, CREATE TABLE TO appuser;

-- Grant role privileges
GRANT CONNECT, RESOURCE TO appuser;

-- Grant admin privileges (use cautiously)
GRANT DBA TO appuser;
```

#### View User Information
```sql
SELECT USERNAME, ACCOUNT_STATUS, CREATED 
FROM DBA_USERS 
WHERE USERNAME LIKE '%app%';
```

---

## 📊 Monitoring and Management

### Database Monitoring Dashboard

```mermaid
graph TB
    Monitor["🔍 Database Monitoring"]
    
    Monitor --> Health["🏥 Health Status"]
    Monitor --> Perf["⚡ Performance"]
    Monitor --> Storage["💾 Storage"]
    Monitor --> Users["👥 Users & Sessions"]
    
    Health --> AlertLog["Alert Log"]
    Health --> Instance["Instance Status"]
    
    Perf --> CPU["CPU Usage"]
    Perf --> Memory["Memory Usage"]
    Perf --> IO["I/O Activity"]
    Perf --> Locks["Locks & Waits"]
    
    Storage --> Tablespace["Tablespace Usage"]
    Storage --> Datafile["Datafile Status"]
    Storage --> Archive["Archive Logs"]
    
    Users --> Active["Active Sessions"]
    Users --> Queries["Running Queries"]
    Users --> Privileges["Privileges"]
    
    style Monitor fill:#b3e5fc
    style Health fill:#ffccbc
    style Perf fill:#fff9c4
    style Storage fill:#c8e6c9
    style Users fill:#f0f4c3
```

#### Check Alert Log
```bash
tail -f $ORACLE_BASE/diag/rdbms/orcl/orcl/trace/alert_orcl.log
```

#### View Database Parameters
```sql
SHOW PARAMETERS;
SHOW PARAMETER memory_target;
```

#### Monitor Active Sessions
```sql
SELECT SID, SERIAL#, USERNAME, STATUS, WAIT_CLASS 
FROM V$SESSION 
WHERE USERNAME IS NOT NULL;
```

#### Check Tablespace Usage
```sql
SELECT TABLESPACE_NAME, 
       SUM(BYTES)/1024/1024 AS MB_USED,
       SUM(BYTES)/1024/1024/1024 AS GB_USED
FROM DBA_DATA_FILES
GROUP BY TABLESPACE_NAME;
```

#### Monitor I/O Activity
```sql
SELECT NAME, PHYS_READS, PHYS_WRITES, PHYS_READ_BYTES, PHYS_WRITE_BYTES
FROM V$DATAFILE;
```

#### Check Redo Log Status
```sql
SELECT GROUP#, STATUS, BYTES/1024/1024 AS SIZE_MB
FROM V$LOG;
```

### Using Enterprise Manager (EM)

#### Start EM
```bash
emctl start dbconsole
```

#### Access EM
Navigate to `https://hostname:1158/em`

### Using SQL*Plus for Administration
```bash
# Connect as sysdba
sqlplus / as sysdba

# Connect as named user
sqlplus username/password@tnsname
```

---

## 🚨 Common Problems and Solutions

### Problem Resolution Flowchart

```mermaid
graph TD
    Start["⚠️ Problem Detected"] --> Step1["📋 Step 1: Check Alert Log<br/>$ORACLE_BASE/diag/rdbms/"]
    Step1 --> Step2["🔍 Step 2: Identify Error Code"]
    Step2 --> Step3{" Issue Type?"}
    
    Step3 -->|Connectivity| A["🔌 Listener Issue"]
    Step3 -->|Memory| B["💾 Memory Problem"]
    Step3 -->|Disk| C["📁 Space Issue"]
    Step3 -->|Lock| D["🔒 Lock Contention"]
    Step3 -->|Corruption| E["💥 Data Corruption"]
    
    A --> A1["Check: lsnrctl status"]
    A1 --> A2["Fix: Restart listener"]
    
    B --> B1["Check: SHOW PARAMETER"]
    B1 --> B2["Fix: Increase SGA/PGA"]
    
    C --> C1["Check: df -h"]
    C1 --> C2["Fix: Add datafile or extend"]
    
    D --> D1["Check: V$SESSION"]
    D1 --> D2["Fix: Kill blocking session"]
    
    E --> E1["Check: RMAN validation"]
    E1 --> E2["Fix: Restore from backup"]
    
    A2 --> End["✅ Problem Resolved"]
    B2 --> End
    C2 --> End
    D2 --> End
    E2 --> End
    
    style Start fill:#ffcdd2
    style End fill:#c8e6c9
    style Step1 fill:#ffe0b2
    style Step2 fill:#fff9c4
    style Step3 fill:#b3e5fc
```

### Problem 1: ORA-01034: ORACLE not available
**Cause**: Database instance is not running

**Solution**:
```bash
# Check if listener is running
lsnrctl status

# Start listener if stopped
lsnrctl start

# Start database instance
sqlplus / as sysdba
SQL> STARTUP
```

### Problem 2: ORA-00600: Internal Error
**Cause**: Internal Oracle error (serious issue)

**Solution**:
```bash
# Check alert log for details
tail -100 $ORACLE_BASE/diag/rdbms/orcl/orcl/trace/alert_orcl.log

# Check trace files
ls -lt $ORACLE_BASE/diag/rdbms/orcl/orcl/trace/

# Contact Oracle Support with trace file information
```

### Problem 3: ORA-01653: Unable to Extend Table
**Cause**: Tablespace is full

**Solution**:
```sql
-- Check tablespace free space
SELECT TABLESPACE_NAME, SUM(BYTES)/1024/1024 AS FREE_MB
FROM DBA_FREE_SPACE
GROUP BY TABLESPACE_NAME;

-- Add new datafile
ALTER TABLESPACE users 
  ADD DATAFILE '/u01/oradata/users03.dbf' SIZE 1G;

-- Or resize existing datafile
ALTER DATABASE DATAFILE '/u01/oradata/users.dbf' 
  RESIZE 5G;

-- Or move object to different tablespace
ALTER TABLE table_name MOVE TABLESPACE users;
```

### Problem 4: ORA-00001: Unique Constraint Violated
**Cause**: Attempting to insert duplicate value in unique column

**Solution**:
```sql
-- Find the constraint
SELECT CONSTRAINT_NAME, CONSTRAINT_TYPE 
FROM DBA_CONSTRAINTS 
WHERE TABLE_NAME = 'YOUR_TABLE';

-- Check for duplicate values
SELECT column_name, COUNT(*) 
FROM your_table 
GROUP BY column_name 
HAVING COUNT(*) > 1;

-- Option 1: Remove duplicate data
DELETE FROM your_table 
WHERE rowid NOT IN (
  SELECT MIN(rowid) 
  FROM your_table 
  GROUP BY column_name
);

-- Option 2: Disable constraint, clean data, re-enable
ALTER TABLE your_table DISABLE CONSTRAINT constraint_name;
-- Clean duplicate data
ALTER TABLE your_table ENABLE CONSTRAINT constraint_name;
```

### Problem 5: ORA-04031: Unable to Allocate Memory
**Cause**: PGA or SGA memory exhausted

**Solution**:
```sql
-- Check memory usage
SHOW PARAMETER sga_target;
SHOW PARAMETER pga_aggregate_target;

-- Increase SGA
ALTER SYSTEM SET sga_target=4G SCOPE=BOTH;

-- Increase PGA
ALTER SYSTEM SET pga_aggregate_target=2G SCOPE=BOTH;

-- Check memory usage by session
SELECT SESS_ID, CATEGORY, ALLOCATED, USED 
FROM V$TEMP_SPACE_HEADER;
```

### Problem 6: Listener Issues - Cannot Connect
**Cause**: Listener not running or misconfigured

**Solution**:
```bash
# Check listener status
lsnrctl status

# Stop and start listener
lsnrctl stop
lsnrctl start

# View listener configuration
cat $ORACLE_HOME/network/admin/listener.ora

# Check TNS configuration
cat $ORACLE_HOME/network/admin/tnsnames.ora

# Test connection
sqlplus username/password@tnsname

# Reload listener without interruption
lsnrctl reload
```

### Problem 7: High CPU Usage
**Cause**: Inefficient queries, missing indexes, or high load

**Solution**:
```sql
-- Find top CPU-consuming sessions
SELECT USERNAME, SID, SERIAL#, CPU_TIME/1000000 AS CPU_SECONDS
FROM V$SESSION
WHERE CPU_TIME > 0
ORDER BY CPU_TIME DESC;

-- Find long-running queries
SELECT SID, SERIAL#, USERNAME, SQL_TEXT, ELAPSED_TIME/1000000 AS ELAPSED_SECONDS
FROM V$SESSION s
JOIN V$SQL sql ON s.SQL_ID = sql.SQL_ID
WHERE ELAPSED_TIME > 60000000
ORDER BY ELAPSED_TIME DESC;

-- Kill problematic session
ALTER SYSTEM KILL SESSION 'SID,SERIAL#';
```

### Problem 8: ORA-12514: TNS Listener Could Not Resolve SERVICE_NAME
**Cause**: Service name not registered with listener

**Solution**:
```bash
# Verify service registration
lsnrctl status

# Check listener.ora
cat $ORACLE_HOME/network/admin/listener.ora

# Register service manually
sqlplus / as sysdba
SQL> ALTER SYSTEM REGISTER;

# Reload listener
lsnrctl reload

# Restart listener if needed
lsnrctl stop
lsnrctl start
```

### Problem 9: Corrupted Datafile
**Cause**: Physical file corruption

**Solution**:
```bash
# Check datafile status
sqlplus / as sysdba
SQL> SELECT NAME, STATUS FROM V$DATAFILE;

# If corrupted, check backup status
SQL> SELECT * FROM V$BACKUP WHERE STATUS='ACTIVE';

# Restore from backup (requires Recovery Manager)
RMAN> RESTORE DATAFILE '/u01/oradata/corrupt.dbf';
RMAN> RECOVER DATAFILE '/u01/oradata/corrupt.dbf';

# Bring datafile online
SQL> ALTER DATABASE DATAFILE '/u01/oradata/corrupt.dbf' ONLINE;
```

### Problem 10: Lock Contention / Deadlocks
**Cause**: Multiple processes accessing same resource

**Solution**:
```sql
-- Find locked objects
SELECT l.SESSION_ID, l.LOCKED_MODE, l.ORACLE_USERNAME, o.OBJECT_NAME
FROM V$LOCKED_OBJECT l
JOIN DBA_OBJECTS o ON l.OBJECT_ID = o.OBJECT_ID;

-- Find blocking sessions
SELECT BLOCKING_SESSION, SID, SERIAL#, USERNAME
FROM V$SESSION
WHERE BLOCKING_SESSION IS NOT NULL;

-- Kill blocking session
ALTER SYSTEM KILL SESSION 'SID,SERIAL#';

-- Detect deadlocks in alert log
grep DEADLOCK $ORACLE_BASE/diag/rdbms/orcl/orcl/trace/alert_orcl.log
```

---

## ⚡ Performance Tuning

### Performance Optimization Cycle

```mermaid
graph TD
    A["📊 Baseline Performance<br/>Establish Metrics"]
    B["🔍 Monitor Continuously<br/>Identify Bottlenecks"]
    C["📈 Analyze Issues<br/>Use AWR/ADDM"]
    D["🛠️ Apply Tuning<br/>Changes"]
    E["✅ Verify Improvements<br/>Compare to Baseline"]
    F{" Goals Met?"}
    
    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F -->|Yes| G["🎉 Deploy to<br/>Production"]
    F -->|No| H["🔄 Iterate &<br/>Continue"]
    H --> C
    G --> B
    
    style A fill:#e1bee7
    style B fill:#bbdefb
    style C fill:#fff9c4
    style D fill:#ffccbc
    style E fill:#c8e6c9
    style F fill:#b3e5fc
    style G fill:#c8e6c9
```

### Memory Tuning Strategy
```sql
-- Check current SGA/PGA sizes
SHOW PARAMETER sga_target;
SHOW PARAMETER sga_max_size;
SHOW PARAMETER pga_aggregate_target;

-- Set Automatic Shared Memory Management
ALTER SYSTEM SET memory_target=8G SCOPE=SPFILE;

-- Or manually configure SGA and PGA
ALTER SYSTEM SET sga_target=6G SCOPE=BOTH;
ALTER SYSTEM SET pga_aggregate_target=2G SCOPE=BOTH;

-- Restart required for permanent changes
SHUTDOWN IMMEDIATE;
STARTUP;
```

### 2. Index Optimization
```sql
-- Find missing indexes
SELECT * FROM V$SQL_PLAN 
WHERE OPERATION = 'FULL TABLE SCAN' 
AND OPTIONS = 'FULL';

-- Create appropriate index
CREATE INDEX idx_tablename_colname 
ON table_name(column_name);

-- Monitor index usage
SELECT * FROM V$OBJECT_USAGE 
WHERE USED = 'N';

-- Remove unused indexes
DROP INDEX unused_index_name;
```

### 3. Query Optimization with EXPLAIN PLAN
```sql
-- View execution plan
EXPLAIN PLAN FOR
SELECT * FROM table_name WHERE condition;

SELECT PLAN_TABLE_OUTPUT 
FROM TABLE(DBMS_XPLAN.DISPLAY());

-- Use AUTOTRACE for detailed analysis
SET AUTOTRACE ON;
SELECT * FROM table_name WHERE condition;
SET AUTOTRACE OFF;
```

### 4. AWR (Automatic Workload Repository) Analysis
```sql
-- Generate AWR report
EXEC DBMS_WORKLOAD_REPOSITORY.CREATE_SNAPSHOT();

-- View snapshot info
SELECT SNAP_ID, SNAP_TIME FROM DBA_HIST_SNAPSHOT 
ORDER BY SNAP_ID DESC;

-- Generate report between snapshots
@?/rdbms/admin/awrrpt.sql
```

### 5. Redo Log Tuning
```sql
-- Check redo log size and activity
SELECT GROUP#, MEMBERS, BYTES/1024/1024 AS SIZE_MB, STATUS
FROM V$LOG;

-- Check archive log mode
ARCHIVE LOG LIST;

-- Enable archive log mode
SHUTDOWN IMMEDIATE;
STARTUP MOUNT;
ALTER DATABASE ARCHIVELOG;
ALTER DATABASE OPEN;
```

---

## 🔐 Backup and Recovery

### Backup Strategy Pyramid

```
                           ▲
                          ╱ ╲
                         ╱   ╲  📅 Daily Incremental Backups
                        ╱     ╲ (Fast, Low Overhead)
                       ╱───────╲
                      ╱         ╲
                     ╱           ╲ 📆 Weekly Full Backups
                    ╱             ╲ (Complete Recovery)
                   ╱───────────────╲
                  ╱                 ╲
                 ╱                   ╲ 📺 Monthly Archive
                ╱                     ╲ (Long-term Storage)
               ╱─────────────────────────╲
              ╱  Recovery Validation    ╲ (Quarterly Testing)
             ╱_____________________________╲
```

### Backup and Recovery Workflow

```mermaid
graph LR
    Backup["💾 Backup<br/>Production DB"]
    
    Backup --> Full["Full Backup<br/>Complete DB"]
    Backup --> Incr["Incremental<br/>Delta Only"]
    
    Full --> Archive["📦 Archive<br/>Secure Storage"]
    Incr --> Archive
    
    Archive --> Test["🧪 Test Recovery<br/>Quarterly"]
    Test --> Success{" Success?"}
    Success -->|Yes| Restore["✅ Ready for<br/>Production Restore"]
    Success -->|No| Diagnose["❌ Diagnose<br/>& Fix"]
    Diagnose --> Backup
    
    style Backup fill:#ffccbc
    style Archive fill:#c8e6c9
    style Test fill:#fff9c4
    style Restore fill:#b3e5fc
```

#### RMAN Configuration
```bash
# Connect to RMAN
rman target /

# Check current configuration
SHOW ALL;

# Configure backup settings
CONFIGURE BACKUP RETENTION POLICY TO RECOVERY WINDOW OF 7 DAYS;
CONFIGURE DEFAULT DEVICE TYPE TO DISK;
CONFIGURE CHANNEL DEVICE TYPE DISK FORMAT '/backup/rman/%d_%T_%s_%p_%c';
```

#### Full Database Backup
```bash
rman target /

# Backup entire database
BACKUP DATABASE;

# Backup with compression
BACKUP COMPRESS DATABASE;

# Backup with verification
BACKUP DATABASE PLUS ARCHIVELOG;
```

#### Incremental Backup
```bash
BACKUP INCREMENTAL LEVEL 0 DATABASE;  # Level 0 = Full
BACKUP INCREMENTAL LEVEL 1 DATABASE;  # Level 1 = Incremental
```

### 2. Restore and Recovery

#### Complete Recovery (To Current Time)
```bash
rman target /

# Restore database
RESTORE DATABASE;

# Recover database
RECOVER DATABASE;

# Open database
ALTER DATABASE OPEN RESETLOGS;
```

#### Incomplete Recovery (Point-in-Time)
```bash
rman target /

# Restore database
RESTORE DATABASE;

# Recover to specific time
RECOVER DATABASE UNTIL TIME '2024-01-15 14:30:00';

# Open database
ALTER DATABASE OPEN RESETLOGS;
```

#### Restore Specific Tablespace
```bash
rman target /

# Take tablespace offline
SQL> ALTER TABLESPACE users OFFLINE IMMEDIATE;

# Restore tablespace
RESTORE TABLESPACE users;
RECOVER TABLESPACE users;

# Bring online
SQL> ALTER TABLESPACE users ONLINE;
```

### 3. Archive Log Management
```bash
# Check archive log mode
ARCHIVE LOG LIST;

# Enable archive log mode
SHUTDOWN IMMEDIATE;
STARTUP MOUNT;
ALTER DATABASE ARCHIVELOG;
ALTER DATABASE OPEN;

# Check archive log destination
SHOW PARAMETER db_recovery_file_dest;
SHOW PARAMETER db_recovery_file_dest_size;

# Configure recovery destination
ALTER SYSTEM SET db_recovery_file_dest='/backup/arch' SCOPE=BOTH;
ALTER SYSTEM SET db_recovery_file_dest_size=100G SCOPE=BOTH;

# List archive logs
ARCHIVE LOG LIST;

# Manually archive logs
ALTER SYSTEM ARCHIVE LOG ALL;
```

### 4. Flashback Technology (11g Feature)
```sql
-- Enable flashback
SHUTDOWN IMMEDIATE;
STARTUP MOUNT;
ALTER DATABASE FLASHBACK ON;
ALTER DATABASE OPEN;

-- Flashback query to past time
SELECT * FROM table_name 
AS OF TIMESTAMP TO_TIMESTAMP('2024-01-15 14:30:00', 'YYYY-MM-DD HH24:MI:SS');

-- Flashback table to point-in-time
FLASHBACK TABLE table_name 
TO TIMESTAMP TO_TIMESTAMP('2024-01-15 14:30:00', 'YYYY-MM-DD HH24:MI:SS');
```

---

## Emergency Procedures

### Scenario 1: Database Won't Start
1. Check alert log: `tail -100 $ORACLE_BASE/diag/rdbms/orcl/orcl/trace/alert_orcl.log`
2. Check listener: `lsnrctl status`
3. Try startup stages:
   ```bash
   sqlplus / as sysdba
   STARTUP NOMOUNT;
   STARTUP MOUNT;
   ALTER DATABASE OPEN;
   ```
4. If issue persists, restore from backup

### Scenario 2: Redo Log Corruption
```sql
-- Identify corrupted redo log
SELECT GROUP#, STATUS, MEMBERS FROM V$LOG;

-- Recover or clear
SQL> RECOVER DATABASE;

-- If recovery fails, clear log (loses recent transactions!)
SQL> ALTER DATABASE CLEAR LOGFILE GROUP 1;
```

### Scenario 3: Complete Data Loss
1. Restore latest complete backup
2. Recover using archive logs
3. Verify data integrity

### Scenario 4: Disk Space Emergency
```bash
# Find largest files
du -h /* | sort -rh | head -20

# Identify old archive logs
find /backup/arch -name "*.arc" -mtime +30 -delete

# Purge old backups in RMAN
RMAN> DELETE NOPROMPT BACKED UP 1 TIMES COMPLETED BEFORE 'SYSDATE-7';
```

---

## ✅ Best Practices Summary

### Daily DBA Checklist

```
┌─────────────────────────────────────────────────────────┐
│          🌅 MORNING - Database Health Check             │
├─────────────────────────────────────────────────────────┤
│  ☐ Check Alert Log for errors                           │
│  ☐ Verify database is running (lsnrctl status)          │
│  ☐ Check disk space utilization                         │
│  ☐ Monitor tablespace usage                             │
│  ☐ Review active sessions and locks                     │
│  ☐ Verify backup completion                             │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│      📊 MIDDAY - Performance & Capacity Review           │
├─────────────────────────────────────────────────────────┤
│  ☐ Check CPU and memory usage                           │
│  ☐ Identify slow queries (Top 10)                       │
│  ☐ Review wait events                                   │
│  ☐ Check I/O performance                                │
│  ☐ Monitor redo log generation rate                     │
│  ☐ Check for long-running transactions                  │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│      🌙 EVENING - Administrative Tasks                  │
├─────────────────────────────────────────────────────────┤
│  ☐ Validate backup integrity                            │
│  ☐ Archive and purge old logs                           │
│  ☐ Update documentation                                 │
│  ☐ Review pending maintenance tasks                     │
│  ☐ Plan for next day's activities                       │
│  ☐ Generate capacity planning report                    │
└─────────────────────────────────────────────────────────┘
```

### Critical Best Practices

| # | Practice | Description | Priority |
|---|----------|-------------|----------|
| 1️⃣ | Regular Backups | Automate daily backups with RMAN, test monthly | 🔴 CRITICAL |
| 2️⃣ | Continuous Monitoring | Use EM or scripts for real-time metrics | 🔴 CRITICAL |
| 3️⃣ | Capacity Planning | Track growth, plan expansion proactively | 🟠 HIGH |
| 4️⃣ | Security | Strong passwords, auditing, role-based access | 🔴 CRITICAL |
| 5️⃣ | Documentation | Maintain runbooks, DR procedures, change logs | 🟠 HIGH |
| 6️⃣ | Patch Management | Apply security patches on schedule | 🔴 CRITICAL |
| 7️⃣ | Recovery Testing | Validate restore procedures quarterly | 🟠 HIGH |
| 8️⃣ | Performance Baseline | Establish metrics, investigate deviations | 🟡 MEDIUM |
| 9️⃣ | Log Management | Archive logs, manage retention properly | 🟠 HIGH |
| 🔟 | Team Training | Keep staff updated on Oracle best practices | 🟡 MEDIUM |

---

## Useful Commands Reference

```bash
# Listener operations
lsnrctl start
lsnrctl stop
lsnrctl status
lsnrctl reload

# RMAN operations
rman target /
rman target / cmdfile=backup.rman log=backup.log

# SQL*Plus operations
sqlplus / as sysdba
sqlplus -L username/password@tnsname

# Database operations
sqlplus / as sysdba
STARTUP / SHUTDOWN IMMEDIATE / STATUS

# Emergency kill
kill -9 <PID>

# Check processes
ps -ef | grep ora_
ps -ef | grep smon
```

---

## Additional Resources

- **Oracle Documentation**: https://docs.oracle.com/cd/E11882_01/database.112/index.htm
- **My Oracle Support (MOS)**: https://support.oracle.com
- **Oracle Learning Library**: https://www.oracle.com/education/
- **Alert Log Analysis**: Regular review of `$ORACLE_BASE/diag/rdbms/`

---

**Last Updated**: 2026-08-18  
**Version**: 1.0 for Oracle Database 11g
