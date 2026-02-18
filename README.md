# AkashDB

A disk-based relational database engine built from scratch in C++17. No external database libraries — every component from page-level file I/O to SQL parsing is implemented from the ground up.

```
┌─────────────────────────────────────────────────┐
│                   SQL Interface                  │
│              (Parser + Executor)                 │
├─────────────────────────────────────────────────┤
│                 Query Executor                   │
│        (Scans, Filters, Projections)            │
├─────────────────────────────────────────────────┤
│               Access Methods                     │
│          (B+Tree Index, Table Heap)             │
├─────────────────────────────────────────────────┤
│              Buffer Pool Manager                 │
│         (Page Cache + LRU-K Replacement)        │
├─────────────────────────────────────────────────┤
│            Disk Manager + WAL                    │
│       (File I/O + Write-Ahead Log)              │
└─────────────────────────────────────────────────┘
```
