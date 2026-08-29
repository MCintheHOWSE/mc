# McQueen × EDB Essentials — 一起複習地圖

> 最後更新：2026-08-29  
> 用途：你和 Cursor 對齊「現在學到哪、缺什麼、下一題練什麼」

## 我現在讀得到的

| 來源 | 狀態 | 內容 |
|------|------|------|
| Google Drive（你貼的連結） | ✅ 已下載 | 15 章複習卡 + 35 張擷圖 + `edbstore.sql` |
| 本 repo `edb/` | ✅ 已整理進 workspace | 同上（Markdown + 圖） |
| Student.pdf / Answer Key | ⚠️ 本機有，未進 git | 414 頁教材 + 答案（太大；需要時你再貼頁碼或截圖） |
| GitHub `MCintheHOWSE/mc` | ⚠️ 幾乎空白 | 只有 Initial commit |
| 延伸筆記（Module3-9、對齊表） | ❌ 不在 Drive 壓縮包裡 | README 有引用路徑，需你再給連結或貼檔 |
| Training Portal 線上課 | ❌ 無法登入 | Demo 2、Drag & Drop 題等需你貼截圖／output |
| Lab 三台 VM（191/192/193） | ❌ 無法 SSH | 你貼指令 output 我才能對照實作 |
| Notion | ❌ 未連線 | 若有筆記在 Notion，需連 MCP 或貼連結 |

## 你的環境 vs 教材（固定對照）

| 項目 | 教材 | 你的 lab |
|------|------|----------|
| 版本 | PostgreSQL **v18** / EPAS 介紹 | 社群 **16.15** |
| OS | Rocky 單機、有外網 | **RHEL 9.4** 三台 |
| 安裝 | PGDG / `edb-as18`（考試） | witness 下載 → **94 rpm 離線包** |
| 節點 | 單機 lab | primary **191** / standby **192** / witness **193** |

**原則：** 觀念照教材；指令以你 PG 16 + 三台架構為準；v18 專有名詞標「版本差異」。

## 15 章索引（複習卡路徑）

| # | 章 | 檔案 | 你筆記裡的 lab 關聯 |
|---|-----|------|---------------------|
| 1 | 架構入門 | [Lesson01](edb/Lesson01_Introduction.md) | 術語、Major Features |
| 2 | 系統架構 | [Lesson02](edb/Lesson02_System_Architecture.md) | commit vs checkpoint；目錄結構 |
| 3 | 安裝 | [Lesson03](edb/Lesson03_Installation.md) | Week 2 已做；`edb-as18` vs `postgresql16-server` |
| 4 | psql | [Lesson04](edb/Lesson04_User_Tools_psql.md) | 已會連線；Conventions Activity |
| 5 | Cluster | [Lesson05](edb/Lesson05_Database_Clusters.md) | initdb 配對；systemctl vs pg_ctl |
| 6 | 設定 | [Lesson06](edb/Lesson06_Database_Configuration.md) | Week 2 conf；Week 3 archive |
| 7 | 資料字典 | [Lesson07](edb/Lesson07_Data_Dictionary.md) | `pg_stat_activity` 等 |
| 8 | 物件管理 | [Lesson08](edb/Lesson08_Managing_Objects.md) | GRANT 三關 — **尚未主線** |
| 9 | 安全 | [Lesson09](edb/Lesson09_Database_Security.md) | Week 2 pg_hba；RLS 可短練 |
| 10 | 監控工具 | [Lesson10](edb/Lesson10_Monitoring_Admin_Tools.md) | PEM = **Week 6 KPI** |
| 11 | SQL | [Lesson11](edb/Lesson11_SQL_Primer.md) | Week 2 playground 已做 |
| 12 | 備份還原 | [Lesson12](edb/Lesson12_Backup_Recovery.md) | archive ✅；**PITR 待完成** |
| 13 | 維護 | [Lesson13](edb/Lesson13_Routine_Maintenance.md) | vacuum / wraparound |
| 14 | COPY | [Lesson14](edb/Lesson14_Data_Loading.md) | `COPY` vs `\copy` |
| 15 | 複寫 HA | [Lesson15](edb/Lesson15_Replication_HA.md) | **Week 5** streaming + EFM |

## 依試用期週次 — 現在該聚焦哪裡

```text
Week 2  ✅ 安裝、psql、基本 conf、pg_hba
Week 3  🔄 備份還原主線（dump 格式、archive、basebackup → PITR 還原）
Week 5  ⏳ Streaming replication + EFM（先讀 Lesson 15，別提前塞進 Week 3）
Week 6  ⏳ PEM
Week 7  ⏳ Barman（Lesson 12 工具比較）
Week 10 ⏳ 健檢（Lesson 7、13 加深）
```

### 建議「現在」複習順序（若 Week 3 進行中）

1. **Lesson 12** — logical vs physical、PITR 元件（對照你做到哪一步）
2. **Lesson 2** — WAL / checkpoint / 目錄（還原時常考）
3. **Lesson 5** — initdb、pg_ctl stop 模式（另 port 還原會用到）
4. **Lesson 6** — `archive_mode`、`reload` vs `restart`
5. 穿插 **Lesson 9** — replication 條目在 `pg_hba` 的預告（Week 5 用）

## 各章學完驗收（摘自你的複習卡）

每章 `.md` 底部有 `- [ ]` checklist。一起複習時你可以說：

- 「考我 Lesson 5 initdb 配對」
- 「用白話講 commit vs checkpoint，再出兩題真假題」
- 「我貼 Week 3 的 `recovery.conf` / output，幫我對照 Lesson 12」

## 還缺、請你補給我的（才能「全部 work」）

1. **延伸筆記** Drive 連結：`Module3-9_筆記.md`、`對齊表.md`
2. **Week 2/3 lab 主文件**（若有獨立 repo 或 Drive）
3. **Training portal** 做錯的題 — 截圖或題幹
4. **三台 VM** — 需要對實作時，貼 `systemctl status`、`SHOW archive_mode`、`ls $PGDATA` 等 output

## 怎麼一起學（你可以直接這樣下指令）

| 你想做的事 | 怎麼說 |
|------------|--------|
| 讀一章 | 「帶我讀 Lesson 12，用考試角度」 |
| 小考 | 「Lesson 5 出 5 題配對 + 2 題真假」 |
| 對 lab | 「我貼 basebackup 指令，幫我對教材哪一步」 |
| 釐清差異 | 「這段 v18 寫法，PG 16 要改什麼」 |
| 追進度 | 「依 checklist，我還缺哪幾章驗收沒打勾」 |

---

**下一步（你選一個就好）：**  
A) 從 **Week 3 / Lesson 12 PITR** 開始帶讀  
B) 先 **15 章快掃**，找出最弱 3 章再深攻  
C) 你貼 **缺的那幾份筆記連結**，我先補齊再一起複習
