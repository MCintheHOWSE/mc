# Lesson 11 — SQL Primer

> **Student.pdf：** p.248–277  
> **整理：** McQueen｜2026-08-28

## 本章在講什麼

SQL 四大類（DDL/DML/DCL/TCL）、constraint、index、JOIN、`EXPLAIN`、v18 新物件（generated column、temporal）。

## 教材視覺輔助（Student.pdf 擷圖）

### Execution Plan 元件（p.268）

![Execution Plan](lesson_images/L11/p268_execution_plan.png)

Seq Scan / Index Scan / Nested Loop 等 — 調校前先會讀 plan。

### Indexes（p.272）

![Indexes](lesson_images/L11/p272_indexes.png)

B-tree 等索引型別與使用時機。

## 重點整理

### SQL 分類

| 類 | 例子 |
|----|------|
| DDL | `CREATE`、`ALTER`、`DROP` |
| DML | `SELECT`、`INSERT`、`UPDATE`、`DELETE` |
| DCL | `GRANT`、`REVOKE` |
| TCL | `BEGIN`、`COMMIT`、`ROLLBACK` |

### Constraint 類型

PRIMARY KEY、UNIQUE、NOT NULL、CHECK、FOREIGN KEY

### v18 差異（你是 PG 16）

- **Virtual Generated Column**、**Temporal Constraint** — 考題可能出；16 未必能實作同款

### EXPLAIN

- `EXPLAIN` vs `EXPLAIN ANALYZE`
- 看 cost、rows、實際時間；判斷是否該加 index

## 與 McQueen lab 差異

- Week 2 playground 已做基本 DML；表已 DROP
- 證照偏 constraint、index、讀 plan

## 學完驗收

- [ ] 能分 DDL/DML/DCL/TCL
- [ ] 能讀簡單 EXPLAIN 輸出
- [ ] 看到 v18 專有名詞能標「版本差異」
