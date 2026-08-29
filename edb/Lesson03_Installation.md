# Lesson 3 — Installation

> **Student.pdf：** p.44–62  
> **整理：** McQueen｜2026-08-28

## 本章在講什麼

單機安裝路線：OS user、套件來源、PGDG／YUM 安裝、`initdb`、環境變數、第一次連線。

## 教材視覺輔助（Student.pdf 擷圖）

### 安裝方式比較（p.50）

![Installation Options](lesson_images/L03/p050_installation_options.png)

Wizard / RPM / YUM — Linux 課程主線是 YUM。

### Rocky Linux 安裝步驟（p.55）

![Rocky Linux Install](lesson_images/L03/p055_rocky_linux_install.png)

repo → disable module → `postgresql18-server` → initdb → systemctl。

## 重點整理

### 部署方式

- Wizard（Windows 圖形）
- RPM 離線包
- **YUM/DNF repo**（Linux 首選，課程主線）

### OS 使用者

- Postgres 以 **daemon/service** 執行（p.47）
- 建議專用 OS user：**postgres**（課程）；EPAS 常見 **enterprisedb**
- 資料目錄與 process 必須屬於該 OS user

### PGDG 安裝步驟（Rocky/RHEL 9 範例）

1. 裝 repo RPM（`pgdg-redhat-repo`）
2. `dnf -qy module disable postgresql`（關 AppStream 內建模組）
3. `dnf install -y postgresql18-server`（server；client 另包）
4. `postgresql-18-setup initdb`
5. `systemctl enable --now postgresql-18`

### 預設值（p.57）

| 項目 | 預設 |
|------|------|
| Data dir | `/var/lib/pgsql/18/data` |
| Superuser | `postgres` |
| Port | `5432` |
| 本機 auth | peer / scram-sha-256 |

### 環境變數（p.59）

| 變數 | 指向 |
|------|------|
| **PATH** | **bin** 目錄（如 `/usr/pgsql-18/bin`） |
| **PGDATA** | data cluster 目錄 |
| PGPORT | 埠 |
| PGUSER / PGDATABASE | 預設連線 |
| **PGPASSWORD** | 預設密碼（非 `.pgpass` 檔） |

### 考試 vs 實作套件名

| 情境 | 套件 |
|------|------|
| **小考（EDB）** | `yum install edb-as18` |
| **你 Week 2 lab（PGDG）** | `postgresql16-server` + `postgresql16` |

## 考題／小考提醒

- PATH → bin；PGDATA → data（勿搞反）
- 安裝後用 `psql` 改 superuser 密碼、改 `pg_hba` 為 scram、**reload**

## 與 McQueen lab 差異

| 教材 | 你 |
|------|-----|
| 單機有外網 PGDG | witness 下載 → **94 rpm 離線包** → 191/192 |
| v18 | **16.15** |
| 只裝 client 陷阱 | 你文件已記：**必須 server+client** |

## 學完驗收

- [ ] 能口述 PGDG 安裝 5 步
- [ ] 能說 PATH / PGDATA / PGPASSWORD 各做什麼
- [ ] 能區分 `edb-as18`（考試）與 `postgresql16-server`（你的 lab）
