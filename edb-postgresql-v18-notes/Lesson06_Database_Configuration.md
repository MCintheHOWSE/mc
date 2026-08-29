# Lesson 6 — Database Configuration

> **Student.pdf：** p.98–126  
> **整理：** McQueen｜2026-08-28

## 本章在講什麼

`postgresql.conf` 參數分類、改法、reload vs restart、WAL／logging／memory／planner／autovacuum。

## 教材視覺輔助（Student.pdf 擷圖）

### postgresql.conf 結構（p.101）

![postgresql.conf](lesson_images/L06/p101_postgresql_conf.png)

一參數一行；`#` 註解；`include` 可拆檔；部分參數需 **restart**。

### WAL 相關參數（p.109）

![WAL Settings](lesson_images/L06/p109_wal_settings.png)

`wal_level`、`fsync`、`max_wal_size`（觸發 checkpoint）、`checkpoint_timeout` 等。

## 重點整理

### 怎麼改參數

- 編輯 `postgresql.conf`，或在 `psql` 用 `ALTER SYSTEM` / `ALTER … SET`
- SQL 改的常寫入 **`postgresql.auto.conf`**
- **reload**：不需重啟的參數（`pg_ctl reload` / `pg_reload_conf()`）
- **restart**：需重啟整個 instance 的參數

### 參數作用範圍

| 範圍 | 例子 |
|------|------|
| session | `SET work_mem = …`（斷線還原） |
| user / database | `ALTER ROLE/DB … SET` |
| cluster | `postgresql.conf` |

### 分類速記

| 類別 | 代表參數 |
|------|----------|
| Connection | `max_connections`、`superuser_reserved_connections` |
| Security | `password_encryption`、`ssl` |
| Memory | `shared_buffers`、`work_mem`、`effective_cache_size` |
| Planner | `random_page_cost`、`seq_page_cost` |
| WAL | `wal_level`、`max_wal_size`、`checkpoint_timeout` |
| Logging | `log_destination`、`logging_collector`、`log_line_prefix` |
| Autovacuum | `autovacuum`、`autovacuum_max_workers`、freeze 相關 |

### 唯讀參數（裝完不能改）

`block_size`、`wal_segment_size`、`data_checksums`、`server_encoding` 等 — 用 `SHOW` 查。

## 與 McQueen lab 差異

- Week 2 已改 conf；Week 3 已設 archive 相關
- v18 預設值 ≠ 你 PG 16 的 `SHOW` 結果

## 學完驗收

- [ ] 能說 reload vs restart 差異
- [ ] 能列 3 類 WAL 參數並各說用途
- [ ] 知道 `postgresql.auto.conf` 從哪來
