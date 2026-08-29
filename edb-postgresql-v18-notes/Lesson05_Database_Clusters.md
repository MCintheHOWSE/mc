# Lesson 5 — Database Clusters

> **Student.pdf：** p.84–97  
> **整理：** McQueen｜2026-08-28

## 本章在講什麼

**Cluster** 的建立與生命週期：`initdb`、`pg_ctl`、start／stop／reload／restart、連線驗證。

## 教材視覺輔助（Student.pdf 擷圖）

### Database Clusters 定義圖（p.86）

![Database Clusters](lesson_images/L05/p086_database_clusters.png)

Cluster = data dir + port + 多個 database（template0/1、postgres）。

## 重點整理

### Cluster 是什麼（p.86）

- 由**單一 server instance** 管理的一組 databases
- 含：**data directory**、**port**、process 群
- 預設會建 `template0`、`template1`、`postgres`

### initdb（p.88–89）

```text
initdb [OPTION]... [DATADIR]
```

未指定 `DATADIR` 時用環境變數 **`PGDATA`**。

#### 選項對照表（Student.pdf p.88）

| 選項 | 說明 |
|------|------|
| **`-D`, `--pgdata`** | Location for this database cluster（叢集 data 目錄） |
| **`-E`, `--encoding`** | Set default encoding for new databases |
| **`-U`, `--username`** | Database superuser name |
| **`-W`, `--pwprompt`** | Prompt for a password for the new superuser |
| **`-X`, `--waldir`** | Location for the write-ahead log directory（WAL 另放目錄） |
| **`--wal-segsize`** | Size of WAL segments, in megabytes |
| **`-k`, `--no-data-checksums`** | Do **not** use data page checksums（社群 PG 教材原文） |
| **`-?`, `--help`** | Show this help, then exit |

#### 線上課 Drag & Drop 正解（initdb Utility Activity）

> 來源：training portal 配對題；右欄描述 → 左欄拖入的選項。

| 拖入選項 | 配對描述 |
|----------|----------|
| **`-D`, `--pgdata`** | Location for this database cluster |
| **`-E`, `--encoding`** | Set default encoding for new databases |
| **`-U`, `--username`** | Database superuser name |
| **`-W`, `--pwprompt`** | Prompt for a password for the new superuser |
| **`-X`, `--waldir`** | Location for the write-ahead log directory |
| **`--wal-segsize`** | Size of wal segments, in megabytes |
| **`-k`, `--data-checksums`** | Use data page checksums |
| **`-?`, `--help`** | Show this help, then exit |
| **`--redwood-like`** | Use Oracle compatible behavior |
| **`--no-redwood-compat`** | Do not install Oracle compatibility features |

**EPAS 專用（你 lab 社群 PG 16 通常沒有）：** `--redwood-like`、`--no-redwood-compat` 是 **Oracle 相容**行為；考試在 EDB／EPAS 脈絡下要會配。

**`-k` 誠實邊界：** Student.pdf 寫 **`-k` = 不要 checksum**（`--no-data-checksums`）；線上活動左欄寫 **`--data-checksums`**、描述是「Use data page checksums」— 以**平台題目配對**為準交卷；實機以 `initdb --help` 為準。

### pg_ctl（p.90）

```text
pg_ctl start | stop | restart | reload | status | promote | init
```

- `-D` 或 `PGDATA` 指定 cluster
- **restart**：整個 instance 重啟（部分參數才生效）
- **reload**：不重啟，載入部分設定變更

### Stop 三模式（p.94）

| 模式 | 行為 |
|------|------|
| smart | 等所有 client 斷線 |
| fast | 預設；正常關閉 |
| immediate | 強制；下次啟動需 recovery |

### McQueen 實務定案

- **日常停啟用 `systemctl`**（`postgresql-16`）
- 教材仍教 `pg_ctl` — 考試要會，lab 以 systemd 為主

### pg_controldata（p.95）

檢視 cluster control file 資訊（checkpoint、WAL 位置等）

## 考題／小考提醒

- cluster 定義（True）
- **initdb** 選項配對（見上表；含 EPAS `--redwood-like`）
- `pg_ctl restart` vs `reload` vs `stop start`（restart 才是標準重啟指令）
- 多 cluster：不同 port + 不同 data dir（與 Week 3 另 port 還原同型）

## 與 McQueen lab 差異

- 已做 `initdb`、`systemctl enable/start`
- Week 3 另 port 還原會再碰 cluster 概念

## 學完驗收

- [ ] 能說 cluster 三要素（dir、port、processes）
- [ ] 能配對 10 個 initdb 選項（含 `-D`、`-X`、`--wal-segsize`）
- [ ] 能區分 reload / restart / stop 三模式
- [ ] 知道何時用 systemctl vs pg_ctl
