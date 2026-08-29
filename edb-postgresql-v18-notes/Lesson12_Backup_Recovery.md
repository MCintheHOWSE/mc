# Lesson 12 — Backup and Recovery

> **Student.pdf：** p.278–320  
> **整理：** McQueen｜2026-08-28

## 本章在講什麼

邏輯備份（`pg_dump`／`pg_restore`／`pg_dumpall`）、實體備份（`pg_basebackup`）、歸檔、**PITR**、增量備份、Barman／pgBackRest 比較。

## 教材視覺輔助（Student.pdf 擷圖）

### Types of Backup（p.280）

![Backup Types](lesson_images/L12/p280_backup_types.png)

Logical vs Physical — 兩條路線要分得清。

### Continuous Archiving（p.292）

![Continuous Archiving](lesson_images/L12/p292_continuous_archiving.png)

`archive_mode` + `archive_command` → WAL 歸檔 — **你 Week 3 已做**。

### Point-in-Time Recovery（p.304）

![PITR](lesson_images/L12/p304_point_in_time_recovery.png)

Base backup + WAL archive → `recovery_target_time` — **Week 3 待完成主線**。

### Barman Architecture（p.311）

![Barman](lesson_images/L12/p311_barman_architecture.png)

第三方工具管 catalog、retention、WAL — Week 7 再裝。

## 重點整理

### 邏輯備份

| 工具 | 範圍 | 格式 |
|------|------|------|
| `pg_dump` | 單 DB | plain/custom/tar/directory |
| `pg_dumpall` | 整 cluster（含 role） | SQL |
| `pg_restore` | 還原 custom 等 | 可平行、選物件 |

### 實體備份

- `pg_basebackup`：線上 base backup
- `pg_verifybackup`：驗證 manifest
- **PITR**：`restore_command` + recovery signal + target time/LSN

### 增量（版本注意）

- 原生 incremental + `pg_combinebackup` = **PG17+**
- 你是 **16**：觀念要會，同款指令做不了

### 工具比較

Barman vs pgBackRest：誰管 WAL、排程、retention、與手動 `pg_basebackup` 差在「工具幫你自動化」

## 與 McQueen lab 差異

| 已會 | 待做 |
|------|------|
| dump 四格式、archive、basebackup | 另目錄實體還原、完整 PITR |

## 學完驗收

- [ ] 能畫 logical vs physical 流程
- [ ] 能說 PITR 需要哪些元件
- [ ] 知道 PG16 與增量備份版本差
