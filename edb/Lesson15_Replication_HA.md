# Lesson 15 — Data Replication and High Availability

> **Student.pdf：** p.359–411  
> **整理：** McQueen｜2026-08-28

## 本章在講什麼

Streaming replication（sync/async）、Logical replication、監控複寫、**EFM**、repmgr、EDB HA 產品圖。

## 教材視覺輔助（Student.pdf 擷圖）

### Streaming Replication（p.363）

![Streaming Replication](lesson_images/L15/p363_streaming_replication.png)

Primary WAL stream 到 Replica — **Week 5 實作主線**。

### Logical Replication（p.375）

![Logical Replication](lesson_images/L15/p375_logical_replication.png)

Publication / Subscription — 選表複寫、升級／整合場景。

### EDB Failover Manager（p.404）

![EFM Overview](lesson_images/L15/p404_efm_overview.png)

EFM **不做複製**，做監視與 **failover promote**；witness 對應你第三台。

## 重點整理

### Physical（Streaming）

| 模式 | 特點 |
|------|------|
| Asynchronous | 預設；primary commit 後再傳 WAL；可能短暫資料差 |
| Synchronous | 等 replica 確認；較少資料遺失、延遲較高 |
| Cascading | replica 再轉給下層 replica |

設定要點：`wal_level=replica`、`max_wal_senders`、`pg_hba` replication 條目、`pg_basebackup -R`

### Logical

- Publication → Subscription
- 用途：選表、跨版本、部分整合
- 與 physical 差：傳的是邏輯變更，不是整個 data dir

### EFM vs repmgr

| 工具 | 角色 |
|------|------|
| **EFM** | EDB 產品；agent + witness；自動 failover、防 split-brain |
| **repmgr** | 開源複製管理；topology、switchover、監控 |

### 你的三台架構

- witness（193）→ EFM witness 角色預告
- primary（191）/ standby（192）→ streaming 尚未設定

## 與 McQueen lab 差異

- **現在不要**把 replication 塞進 Week 3
- Week 5 HA + EFM 才是實作時間

## 學完驗收

- [ ] 能畫 primary → standby WAL stream
- [ ] 能說 async vs sync 取捨
- [ ] 能說 EFM 與 replication 各負責什麼
- [ ] 能說 logical vs physical 用途差
