# Lesson 7 — Data Dictionary

> **Student.pdf：** p.127–136  
> **整理：** McQueen｜2026-08-28

## 本章在講什麼

系統 catalog、管理函式、**`pg_stat_*` 視圖** — 監控與除錯的「資料字典」。

## 教材視覺輔助（Student.pdf 擷圖）

### System Catalog Schema（p.129）

![System Catalog](lesson_images/L07/p129_system_catalog.png)

`pg_catalog` 底下 catalog 表存放 metadata。

### System Information Views（p.135）

![System Views](lesson_images/L07/p135_system_views.png)

`pg_stat_activity`、`pg_locks`、`pg_stat_database` 等 — DBA 日常必開。

## 重點整理

### Catalog vs View

| 類型 | 用途 | 例子 |
|------|------|------|
| Catalog 表 | 存物件定義 | `pg_class`、`pg_database` |
| 資訊視圖 | 即時狀態／統計 | `pg_stat_activity`、`pg_stat_user_tables` |
| 管理函式 | 操作／查大小 | `pg_cancel_backend`、`pg_size_pretty` |

### 實務常用

| 需求 | 去哪看 |
|------|--------|
| 誰在連、跑什麼 SQL | `pg_stat_activity` |
| 鎖等待 | `pg_locks`、`pg_blocking_pids()` |
| 表／DB 大小 | `pg_*_size` + `pg_size_pretty` |
| 死元組多不多 | `pg_stat_user_tables.n_dead_tup` |
| HBA 規則 | `pg_hba_file_rules` |
| 殺查詢 | `pg_cancel_backend`（溫和）vs `pg_terminate_backend`（強制） |

## 與 McQueen lab 差異

- Week 3 驗證用過部分 SQL；尚未系統練 cancel/terminate
- Week 10 健檢會再加深

## 學完驗收

- [ ] 能從 `pg_stat_activity` 找 PID 並 cancel
- [ ] 能說 catalog 與 stat view 差異
- [ ] 能列 3 個常用 `pg_stat_*` 視圖
