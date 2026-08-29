# Lesson 13 — Routine Maintenance Tasks

> **Student.pdf：** p.321–345  
> **整理：** McQueen｜2026-08-28

## 本章在講什麼

VACUUM、bloat、transaction ID **wraparound**、autovacuum、`REINDEX`。

## 教材視覺輔助（Student.pdf 擷圖）

### Routine Vacuuming（p.328）

![Routine Vacuuming](lesson_images/L13/p328_routine_vacuuming.png)

MVCC 產生 dead tuple → vacuum 標記可重用空間。

### XID Wraparound（p.334）

![XID Wraparound](lesson_images/L13/p334_xid_wraparound.png)

transaction ID 用盡會停庫 — autovacuum freeze 防線。

## 重點整理

### VACUUM vs VACUUM FULL

| | VACUUM | VACUUM FULL |
|---|--------|-------------|
| 鎖 | 較輕 | **會鎖表** |
| 空間 | 標記可重用 | 重寫表、還空間給 OS |
| 用途 | 日常 | 極端 bloat、離峰 |

### Autovacuum

- 背景自動跑；參數：`autovacuum_max_workers`、cost delay/limit、per-table 閾值
- **Freeze** 防止 XID wraparound

### REINDEX

索引膨脹或損壞時；`REINDEX` / `reindexdb`

### v17+ 改進

教材提到 vacuum 效能改進 — 你是 16，知道有差異即可。

## 與 McQueen lab 差異

- 尚未當週次主線，但證照／口試很愛
- 可在現有 16 上 `VACUUM (VERBOSE, ANALYZE)` 短練

## 學完驗收

- [ ] 能說 MVCC → dead tuple → vacuum 故事
- [ ] 能說 wraparound 為什麼危險
- [ ] 能區分 VACUUM vs VACUUM FULL
