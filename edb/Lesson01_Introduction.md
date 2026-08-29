# Lesson 1 — Introduction and Architectural Overview

> **Student.pdf：** p.3–18  
> **整理：** McQueen｜2026-08-28

## 本章在講什麼

PostgreSQL／EDB 生態入門：產品線、歷史、**Major Features**、四層架構圖、限制數字、術語表。不要求你現在重裝 lab。

## 教材視覺輔助（Student.pdf 擷圖）

> 由 `EDB Essentials for PostgreSQL v18_Student.pdf` 擷取，僅供個人複習；版權屬 EDB。

### 四層架構總覽（p.14）

![Architectural Overview](lesson_images/L01/p014_architectural_overview.png)

Client → User process → Shared memory + Background processes → Storage

### 術語對照表（p.16）

![Object Names](lesson_images/L01/p016_object_names.png)

Relation／Tuple／Attribute／Page／Buffer — 後面章節會一直用到。

## 重點整理

### EDB 產品圖（概念）

- 底層：Community PostgreSQL、Enterprise Postgres、**Oracle Compatible（EPAS）**
- 上層：HA、監控（PEM）、遷移、備份工具、AI Factory 等
- 你試用期 lab 目前是 **社群 PG 16**，EPAS 對照留 Week 4

### Major Features（證照高頻）

| 主題 | 要會一句 |
|------|----------|
| ACID | 交易可靠 |
| WAL | 先寫 log 再改 data |
| MVCC | 讀寫不互鎖；舊版本靠 vacuum 清 |
| Partition / Tablespace | 大表切分／磁碟分層 |
| Parallel query | 大掃描可平行 |
| `pg_hba` / SSL / RLS | 連線與列級安全 |
| Physical / Logical replication | 實體串流 vs 邏輯發佈訂閱 |
| `pg_basebackup` + PITR | 實體備份 + 時間點還原 |
| `pg_upgrade` | 大版本升級工具 |

### 架構四層（p.14）

Client／connectors → User process（backend）→ Shared memory + Background processes → OS cache → Storage

### 術語對照（p.16）

| 業界 | Postgres |
|------|----------|
| Table / Index | **Relation** |
| Row | **Tuple** |
| Column | **Attribute** |
| Data block（磁碟） | **Page** |
| Page（記憶體） | **Buffer** |

### General Database Limits（數字題可能出）

表最大約 **32TB**、單欄最大約 **1GB**、欄數約 **250–1600**（依型別）。以教材／`SHOW` 為準，勿背死。

## 考題／小考提醒

- 術語五組對照
- Major Features 能口述「為什麼可靠／可擴／可還原」
- EPAS vs Community 差異（Oracle 相容、工具、OS user 常為 `enterprisedb`）

## 與 McQueen lab 差異

| 教材 | 你 |
|------|-----|
| Rocky 單機、有外網 | RHEL 9.4 三台；primary/standby 離線包 |
| v18 / EPAS 介紹 | 社群 **16.15** |
| Lab Setup Guidelines | **不必照課重裝** |

## 學完驗收

- [ ] 能畫／講四層架構
- [ ] Relation／Tuple／Page／Buffer 各是什麼
- [ ] 能列 5 個以上 Major Features 並各用一句話說明
