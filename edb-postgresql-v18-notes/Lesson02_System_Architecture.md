# Lesson 2 — System Architecture

> **Student.pdf：** p.19–43  
> **整理：** McQueen｜2026-08-28

## 本章在講什麼

Postgres **怎麼跑**：process 模型、shared memory、utility processes、WAL／checkpoint、目錄結構、page 布局。

## 教材視覺輔助（Student.pdf 擷圖）

### Cluster／記憶體／WAL 一圖（p.22）

![Cluster memory WAL](lesson_images/L02/p022_cluster_memory_wal.png)

Postmaster、shared buffers、WAL segments、`$PGDATA` 各區塊的關係。

### Utility Processes（p.24）

![Utility Processes](lesson_images/L02/p024_utility_processes.png)

Checkpointer、BGWriter、WAL Writer、Logger 各負責什麼。

### Commit vs Checkpoint（p.34）

![Commit vs Checkpoint](lesson_images/L02/p034_commit_vs_checkpoint.png)

**必考：** commit 寫 WAL；checkpoint 刷 data page。

### Data Directory Layout（p.38）

![Data Directory Layout](lesson_images/L02/p038_data_directory_layout.png)

`base`／`global`／`pg_wal`／`log`／conf 對應圖。

### Activity：Sample Data Directory（p.40）

![Sample Data Directory](lesson_images/L02/p040_sample_data_directory.png)

`pg_tblspc` symlink、`base` 底下 OID 資料夾 — 線上課 Demo 2 主題。

## 重點整理

### Process 模型

- **Postmaster**：監聽 port、接連線、fork backend、管理 utility processes
- **一 session 一個 backend**（`postgres` process）；**用 process，不是 thread**
- Utility：**checkpointer**、bgwriter、walwriter、logger、autovacuum、archiver、logical rep launcher、（v18）IO workers

### 記憶體

| 區域 | 說明 |
|------|------|
| `shared_buffers` | 共享 data page cache（常設約 1/4 RAM） |
| `wal_buffers` | WAL 緩衝（常約 shared_buffers 的 1/16） |
| `work_mem` 等 | 每 session 工作記憶體 |

### Commit ≠ Checkpoint（必考）

| | Commit | Checkpoint |
|---|--------|------------|
| 保證 | WAL 已持久化 | 髒 data page 刷進 data files |
| 誰做 | WAL writer 等 | **Checkpointer** |
| 目的 | 交易耐久 | 縮短 crash recovery 時間 |

### Cluster 定義

一份 **data directory** + 一個 **port** + 一組 **processes**；一台主機可跑多個 cluster（不同 port／目錄）。

### 目錄（`$PGDATA`）

| 目錄 | 用途 |
|------|------|
| `base/` | 各 database 的 relation 檔 |
| `global/` | cluster 級 catalog |
| `pg_wal/` | WAL 檔（不是人看的 log） |
| `log/` | 文字 log（LOGGER） |
| `pg_tblspc/` | tablespace symlink |
| `postgresql.conf` / `pg_hba.conf` | 設定與存取控制 |

### 實體檔案

- Relation 檔案以 **1GB** 為一段切檔（p.39）
- Page 預設約 **8KB**（`block_size`）

### SQL 處理流程（p.35）

Parse → Rewrite → Plan → Execute

## 考題／小考（系統回饋定案）

| # | 答案 |
|---|------|
| checkpoint 程序 | **checkpointer** |
| 聽連線 | **postmaster** |
| pguser 處理 SQL | **False** |
| cluster 定義 | **True** |
| relation segment | **1GB** |
| daemon/service | **True** |
| 安裝 client（考試） | **yum install edb-as18** |
| 密碼環境變數 | **PGPASSWORD** |
| PATH 指 data dir | **False** |
| 重啟 cluster | **pg_ctl restart** |

## 與 McQueen lab 差異

- 教材 `/usr/pgsql-18`；你是 `/usr/pgsql-16`
- 線上 **Demo 2**（`ls …/data/log`）**不在** Student.pdf，只在 training portal
- Week 3 已做 WAL archive；v18 AIO workers 你機上可能沒有

## 學完驗收

- [ ] 能指認 postmaster vs backend vs checkpointer
- [ ] 能說 commit 與 checkpoint 差異
- [ ] 能對照 `base`／`pg_wal`／`log` 各放什麼
