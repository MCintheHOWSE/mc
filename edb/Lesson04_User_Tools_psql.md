# Lesson 4 — User Tools（Command Line / psql）

> **Student.pdf：** p.63–83  
> **整理：** McQueen｜2026-08-28

## 本章在講什麼

**psql**（線上課稱 edb-psql）客戶端：連線、meta 指令慣例、歷史／輸出、變數、條件式、資訊指令。

## 教材視覺輔助（Student.pdf 擷圖）

### psql Conventions（p.68）

![psql Conventions](lesson_images/L04/p068_psql_conventions.png)

Conventions Activity 對照這頁：`\` 開頭、`*`/`?` 萬用字元、雙引號精確名稱。

## 重點整理

### psql 是什麼

- Postgres 的 **CLI**
- 可執行 **SQL** 與 **meta commands**（`\` 開頭）兩套東西

### 連線

```text
psql -h HOST -p PORT -U USER -d DATABASE
```

環境變數：`PGDATABASE`、`PGHOST`、`PGPORT`、`PGUSER`

**McQueen 定案：** 本機 Unix socket **不要亂設 `PGHOST`**

### edb-psql 慣例（p.68 — Conventions Activity）

**是 meta 指令慣例：**

| 慣例 | 說明 |
|------|------|
| 以 `\` 開頭 | 如 `\l`、`\d`、`\q` |
| `*`、`?` 萬用字元 | `\d` 等 pattern 比對 |
| 雙引號 | 精確物件名、保留大小寫 |

**不是 edb-psql 慣例：**

- meta「會改變 SQL 語意」這類模糊說法
- 「Commands are related to SQL commands」（在講 SQL 本身）
- **`COPY` 寫伺服器端檔案**（SQL／server 行為；檔案須 server 可讀）

### 常用 meta

| 指令 | 用途 |
|------|------|
| `\l` | 列 database |
| `\c db user` | 切換 DB／user |
| `\d[+]` | 描述表／索引等 |
| `\o file` | 輸出導向檔案 |
| `\e` | 編輯 query buffer |
| `\s` | 歷史 |
| `\set` / `\unset` | 變數 |
| `\if` … `\endif` | 條件式腳本 |

### 特殊變數

`AUTOCOMMIT`、`ON_ERROR_STOP`、`VERBOSITY`、`PROMPT1` 等

### 啟動行為（p.69）

- 讀 `~/.psqlrc`（`-X` 可跳過）
- `-f` 執行腳本；`-c` 執行單指令後離開

## 考題／小考提醒

- meta vs SQL 分層
- Conventions 三條（`\`、萬用字元、雙引號）
- `\copy`（client）vs `COPY`（server）— 見 Lesson 14

## 與 McQueen lab 差異

- 已會連線、CRUD、`\dt`
- 可選：用同目錄 `edbstore.sql` 當練習庫（勿寫進 Week 2 正式主文件）

## 學完驗收

- [ ] 能區分 SQL 與 `\` meta
- [ ] 能列 5 個常用 meta 並說用途
- [ ] Conventions Activity 六張卡能分對
