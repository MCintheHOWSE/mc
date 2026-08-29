# Lesson 10 — Monitoring and Admin Tools Overview

> **Student.pdf：** p.211–247  
> **整理：** McQueen｜2026-08-28

## 本章在講什麼

**pgAdmin** 網頁 GUI 操作概覽 + **PEM（Postgres Enterprise Manager）** 架構介紹。

## 教材視覺輔助（Student.pdf 擷圖）

### pgAdmin 介紹（p.213）

![pgAdmin Intro](lesson_images/L10/p213_pgadmin_intro.png)

註冊 server、Query Tool、備份還原 GUI — 會點即可。

### PEM Architecture（p.243）

![PEM Architecture](lesson_images/L10/p243_pem_architecture.png)

PEM Server + Agent + 被管主機 Postgres — **試用期 Week 6 KPI**。

## 重點整理

### pgAdmin（課程 lab）

- Linux 安裝 → Web UI → Register Server
- 可做：查詢、建 DB、schema、備份還原、維護
- 連線失敗：先查 listen、`pg_hba`、防火牆

### PEM（試用期重點）

| 元件 | 角色 |
|------|------|
| PEM Server | 集中儲存監控資料、Web 介面 |
| PEM Agent | 裝在被管主機，回報指標 |
| Backend DB | PEM 自己的 metadata DB |

能講：CPU、連線數、磁碟、replication lag 等監控概念。

## 與 McQueen lab 差異

| 教材 | 你 |
|------|-----|
| pgAdmin 當主線 lab | **非 KPI**；知道能做什麼即可 |
| PEM 概覽 | **Week 6** 才實作 |

## 學完驗收

- [ ] 能說 pgAdmin vs PEM 各自幹嘛
- [ ] 能畫 PEM 三元件
- [ ] pgAdmin 連不上時先查哪兩個設定
