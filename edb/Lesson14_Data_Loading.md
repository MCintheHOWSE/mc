# Lesson 14 — Data Loading (COPY)

> **Student.pdf：** p.348–357  
> **整理：** McQueen｜2026-08-28

## 本章在講什麼

**`COPY`** 在表與檔案間搬資料；server 端 vs client 端；`COPY FREEZE`。

## 教材視覺輔助（Student.pdf 擷圖）

### The COPY Command（p.351）

![COPY Command](lesson_images/L14/p351_copy_command.png)

**檔案必須是 database server 能存取的路徑** — 不是 client 本機路徑。

## 重點整理

### COPY TO / COPY FROM

```sql
COPY table TO '/path/on/server/file.csv' WITH (FORMAT csv, HEADER);
COPY table FROM '/path/on/server/file.csv' …;
```

### COPY vs \copy（psql）

| | `COPY`（SQL） | `\copy`（psql meta） |
|---|---------------|----------------------|
| 執行端 | **Server** 讀寫檔 | **Client** 讀寫檔，透過連線傳資料 |
| 路徑 | Server 檔案系統 | 你筆電上的檔 |

這也是 Conventions Activity 裡「COPY 不是 edb-psql 慣例」的原因。

### COPY FREEZE

大量載入時可減少後續 vacuum 成本；有使用條件限制，了解即可。

## 與 McQueen lab 差異

- 試用期主線是 dump／MTK，不是 COPY
- 證照可能考 server vs client 路徑差異

## 學完驗收

- [ ] 能說 COPY 檔案路徑在 server 還是 client
- [ ] 能區分 `COPY` 與 `\copy`
- [ ] 知道 COPY FREEZE 大概在優化什麼
