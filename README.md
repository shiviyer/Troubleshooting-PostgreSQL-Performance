# 🐘 PostgreSQL Performance Troubleshooting Scripts

> **35 SQL and Python scripts for diagnosing PostgreSQL performance problems**

[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16%20|%2018-336791?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)
[![Scripts](https://img.shields.io/badge/Scripts-35-brightgreen?style=for-the-badge)]()
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen.svg?style=for-the-badge)](CONTRIBUTING.md)
[![Maintained](https://img.shields.io/badge/Maintained-Yes-green.svg?style=for-the-badge)]()

---

## 📖 Table of Contents

- [Overview](#overview)
- [Why This Repository?](#why-this-repository)
- [Quick Start](#quick-start)
- [Repository Structure](#repository-structure)
- [Script Categories & Index](#script-categories--index)
- [PostgreSQL Version Compatibility Matrix](#postgresql-version-compatibility-matrix)
- [Prerequisites](#prerequisites)
- [Usage Guide](#usage-guide)
- [Script Header Convention](#script-header-convention)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)

---

## Overview

This repository holds **35 scripts** for Database Administrators, Performance Engineers, and Site Reliability Engineers who run PostgreSQL:

- **15 SQL scripts in `scripts/`**, sorted into 10 categories. Each one has a header with its purpose, output columns and notes.
- **20 older scripts in the top folder** (16 SQL, 4 Python), kept for reference. They have no standard header, and not all of them run on current PostgreSQL versions.

The scripts in `scripts/` only read data. We ran them on PostgreSQL 16.16 and 18.7 in December 2026, and the index below shows the result for each one. PostgreSQL 15 and 17 were not part of that test. Test on your own system before you use any script in production.

---

## Why This Repository?

PostgreSQL performance troubleshooting requires deep knowledge of its internals: the query planner, MVCC, WAL, buffer pool, autovacuum, lock manager, and more. These scripts come from years of field experience, from single-node setups to multi-terabyte sharded clusters.

**Use cases include:**
- Finding the slowest queries and the ones that read most from disk
- Seeing which sessions block each other
- Finding indexes that are never used
- Checking dead rows and transaction ID wraparound risk
- Checking replication lag and WAL kept by replication slots
- Reviewing connections, cache hit rate, checkpoints and wait events

---

## Quick Start

```bash
# Clone the repository
git clone https://github.com/shiviyer/Troubleshooting-PostgreSQL-Performance.git
cd Troubleshooting-PostgreSQL-Performance

# Run any SQL script directly against your database
psql -h <host> -U <user> -d <database> -f scripts/01_query_performance/top_slow_queries.sql

# Or paste into psql interactively
psql -h <host> -U <user> -d <database>
\i scripts/01_query_performance/top_slow_queries.sql
```

> **Tip:** The query performance scripts require the `pg_stat_statements` extension. Enable it with:
> ```sql
> CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
> ```
> And add `pg_stat_statements` to `shared_preload_libraries` in `postgresql.conf`.

---

## Repository Structure

```
Troubleshooting-PostgreSQL-Performance/
├── README.md
├── CONTRIBUTING.md
├── LICENSE
├── CHANGELOG.md
├── scripts/
│   ├── 01_query_performance/       # 3 scripts
│   ├── 02_index_analysis/          # 1 script
│   ├── 03_vacuum_bloat/            # 2 scripts
│   ├── 04_lock_concurrency/        # 1 script
│   ├── 05_connection_session/      # 1 script
│   ├── 06_replication_ha/          # 2 scripts
│   ├── 07_io_storage/              # 2 scripts
│   ├── 08_memory_caching/          # 1 script
│   ├── 09_autovacuum_maintenance/  # 1 script
│   └── 10_wait_events_statistics/  # 1 script
├── PSQL-Top-Idx.py
├── PostgreSQL-slow-log-analyzer.py
├── detect_blocking_queries.sql
├── long-running-queries.sql
├── pg-avg-queue-length.sql
├── pg-block.sql
├── pg-del-diskIO.sql
├── pg-forecast-cpu.sql
├── pg-lock-time.sql
├── pg-queries-mutex.sql
├── pg-query-forensics.sql
├── pg-session-activities.sql
├── pg-thread-perf.py
├── pg_activities_blocks.sql
├── pg_deadlock_detect.sql
├── pg_disk_stat.sql
├── pg_query_mutex_contention.sql
├── pg_wait_resource.sql
├── postgres-bgwrtr-ckpt.sql
└── top-sql.py
```

---

## Script Categories & Index

### 01 · Query Performance (3 scripts)

| # | Script | Description | Runs on (tested) |
|---|--------|-------------|------------------|
| 01 | [`query_forensics.sql`](scripts/01_query_performance/query_forensics.sql) | Active queries with their locks, blockers, waits and pg_stat_statements figures | 16, 18 |
| 02 | [`top_io_queries.sql`](scripts/01_query_performance/top_io_queries.sql) | Top 20 queries by physical and logical I/O reads | 16 only: a column it uses was renamed in PostgreSQL 17 |
| 03 | [`top_slow_queries.sql`](scripts/01_query_performance/top_slow_queries.sql) | Top 25 slowest queries by total execution time from pg_stat_statements | 16, 18 |

### 02 · Index Analysis (1 script)

| # | Script | Description | Runs on (tested) |
|---|--------|-------------|------------------|
| 04 | [`unused_indexes.sql`](scripts/02_index_analysis/unused_indexes.sql) | Indexes never scanned since last statistics reset | 16, 18 |

### 03 · Vacuum & Bloat (2 scripts)

| # | Script | Description | Runs on (tested) |
|---|--------|-------------|------------------|
| 05 | [`dead_tuple_hotspots.sql`](scripts/03_vacuum_bloat/dead_tuple_hotspots.sql) | Tables with the highest dead tuple counts and ratios | 16, 18 |
| 06 | [`freeze_wraparound_risk.sql`](scripts/03_vacuum_bloat/freeze_wraparound_risk.sql) | Tables at risk of transaction ID wraparound | 16, 18 |

### 04 · Lock & Concurrency (1 script)

| # | Script | Description | Runs on (tested) |
|---|--------|-------------|------------------|
| 07 | [`detect_blocking_queries.sql`](scripts/04_lock_concurrency/detect_blocking_queries.sql) | All blocking/waiting query pairs with lock type and duration | 16, 18 |

### 05 · Connection & Session Management (1 script)

| # | Script | Description | Runs on (tested) |
|---|--------|-------------|------------------|
| 08 | [`connection_summary.sql`](scripts/05_connection_session/connection_summary.sql) | Connection count by state, user, database, and application | 16, 18 |

### 06 · Replication & High Availability (2 scripts)

| # | Script | Description | Runs on (tested) |
|---|--------|-------------|------------------|
| 09 | [`replication_slot_lag.sql`](scripts/06_replication_ha/replication_slot_lag.sql) | Replication slot lag and risk of WAL accumulation | 16, 18 |
| 10 | [`streaming_replication_status.sql`](scripts/06_replication_ha/streaming_replication_status.sql) | Streaming replication lag in bytes and seconds per standby | 16, 18 |

### 07 · I/O & Storage (2 scripts)

| # | Script | Description | Runs on (tested) |
|---|--------|-------------|------------------|
| 11 | [`bgwriter_checkpoint_stats.sql`](scripts/07_io_storage/bgwriter_checkpoint_stats.sql) | Background writer and checkpoint statistics with tuning hints | 16 only: checkpoint columns moved to `pg_stat_checkpointer` in PostgreSQL 17 |
| 12 | [`pg15_io_stats.sql`](scripts/07_io_storage/pg15_io_stats.sql) | pg_stat_io view: detailed I/O accounting. The view exists from PostgreSQL 16 | 16. On 18 the first section fails |

### 08 · Memory & Caching (1 script)

| # | Script | Description | Runs on (tested) |
|---|--------|-------------|------------------|
| 13 | [`cache_hit_rate_global.sql`](scripts/08_memory_caching/cache_hit_rate_global.sql) | Global and per-database buffer cache hit ratios | 16, 18. The `shared_buffers` section fails on both |

### 09 · Autovacuum & Maintenance (1 script)

| # | Script | Description | Runs on (tested) |
|---|--------|-------------|------------------|
| 14 | [`transaction_id_age_risk.sql`](scripts/09_autovacuum_maintenance/transaction_id_age_risk.sql) | Tables sorted by transaction ID age proximity to wraparound limit | 16, 18 |

### 10 · Wait Events & Statistics (1 script)

| # | Script | Description | Runs on (tested) |
|---|--------|-------------|------------------|
| 15 | [`wait_event_profile.sql`](scripts/10_wait_events_statistics/wait_event_profile.sql) | Snapshot of what active backends are waiting on right now | 16, 18 |

---

## PostgreSQL Version Compatibility Matrix

| Feature / View | PG 15 | PG 16 | PG 17 | PG 18 |
|----------------|-------|-------|-------|-------|
| `pg_stat_statements` | ✅ | ✅ | ✅ | ✅ |
| `pg_stat_io` | ❌ | ✅ | ✅ | ✅ |
| `pg_stat_progress_vacuum` | ✅ | ✅ | ✅ | ✅ |
| `pg_buffercache` extension | ✅ | ✅ | ✅ | ✅ |
| `pg_backend_memory_contexts` | ✅ | ✅ | ✅ | ✅ |
| Logical replication enhanced stats | ❌ | ✅ | ✅ | ✅ |
| JIT expression caching improvements | ❌ | ✅ | ✅ | ✅ |
| Enhanced queryid tracking | ❌ | ❌ | ✅ | ✅ |
| Asynchronous I/O (expanded pg_stat_io) | ❌ | ❌ | ❌ | ✅ |
| `pg_stat_replication_slots` | ✅ | ✅ | ✅ | ✅ |

> For the versions each script was tested on, use the index above.

---

## Prerequisites

**Required Extension:**
```sql
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;  -- Query performance scripts
```

**Required postgresql.conf settings:**
```ini
shared_preload_libraries = 'pg_stat_statements'
pg_stat_statements.track = all
pg_stat_statements.max = 10000
log_min_duration_statement = 1000
log_lock_waits = on
log_checkpoints = on
log_autovacuum_min_duration = 250
track_io_timing = on
track_activity_query_size = 4096
```

**Required Privileges:**
```sql
GRANT pg_monitor TO your_dba_user;
GRANT pg_read_all_stats TO your_dba_user;
```

---

## Usage Guide

### Running SQL Scripts

```bash
# Run a single script
psql -h localhost -U postgres -d mydb -f scripts/01_query_performance/top_slow_queries.sql
```

### Typical Troubleshooting Workflows

**High CPU:**
1. `scripts/01_query_performance/top_slow_queries.sql`
2. `scripts/10_wait_events_statistics/wait_event_profile.sql`

**High I/O:**
1. `scripts/01_query_performance/top_io_queries.sql`
2. `scripts/07_io_storage/pg15_io_stats.sql`
3. `scripts/07_io_storage/bgwriter_checkpoint_stats.sql`

**Lock/Blocking:**
1. `scripts/04_lock_concurrency/detect_blocking_queries.sql`
2. `scripts/01_query_performance/query_forensics.sql`

**Vacuum/Bloat Emergency:**
1. `scripts/03_vacuum_bloat/freeze_wraparound_risk.sql`
2. `scripts/03_vacuum_bloat/dead_tuple_hotspots.sql`
3. `scripts/09_autovacuum_maintenance/transaction_id_age_risk.sql`

---

## Script Header Convention

Scripts in `scripts/` follow this documentation standard:

```sql
-- ============================================================
-- Script:      script_name.sql
-- Category:    [Category Name]
-- Description: One-line purpose summary
--
-- Usage:       psql -f scripts/category/script_name.sql
--              Optional: \set variable_name 'value' before running
--
-- Parameters:  variable_name (default: value) — description
--
-- Output:      Description of columns returned
--
-- Notes:       - Any important behavioral notes
--              - Side effects (most scripts are read-only)
--
-- PG_VERSION:  15, 16, 17, 18
-- Author:      Shiv Iyer
-- Repository:  https://github.com/shiviyer/Troubleshooting-PostgreSQL-Performance
-- Last Updated: 2025-01
-- ============================================================
```

---

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on:
- Code style and header format requirements
- Testing against multiple PostgreSQL versions
- Pull request process
- Adding new script categories

---

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

## Author

**Shiv Iyer** — PostgreSQL Performance Expert & Database Architect
- GitHub: [@shiviyer](https://github.com/shiviyer)
- Repository: [Troubleshooting-PostgreSQL-Performance](https://github.com/shiviyer/Troubleshooting-PostgreSQL-Performance)

---

*⭐ If this repository saves you time during a production incident, please consider starring it!*
