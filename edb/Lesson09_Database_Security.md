# Lesson 9 — Database Security

> **Student.pdf：** p.181–210  
> **整理：** McQueen｜2026-08-28

## 本章在講什麼

安全三要件、`pg_hba.conf`、認證方法、**RLS**、加密與最佳實務。

## 教材視覺輔助（Student.pdf 擷圖）

### Levels of Security（p.186）

![Security Levels](lesson_images/L09/p186_security_levels.png)

IP → DB 登入 → Schema → Table → **Row（RLS）** 多層防護。

### pg_hba.conf（p.189）

![pg_hba.conf](lesson_images/L09/p189_pg_hba_conf.png)

由上而下比對；改完要 **reload**。

### Row Level Security（p.194）

![RLS](lesson_images/L09/p194_row_level_security.png)

表級 SELECT 不夠；開 RLS + policy 才能限制「看得到哪些列」。

## 重點整理

### CIA

- **Confidentiality** 機密性
- **Integrity** 完整性
- **Availability** 可用性

### 認證方法（五大類）

| 類 | 方法 |
|----|------|
| 不檢查 | `trust`、`reject` |
| 密碼 | `scram-sha-256`（佳）、`password`（弱） |
| OS | `peer`、`ident`、PAM |
| 集中 | LDAP、RADIUS |
| 憑證 | `cert`、oauth |

### 常見錯誤訊息

- `no pg_hba.conf entry` → 規則沒蓋到 client IP／user／db
- `password authentication failed` → 密碼或 user 錯
- 改 `pg_hba` 後忘 **reload**

### 建議

- 5432 不要裸露在網際網路
- 少用 `trust`
- 備份檔也是機密

## 與 McQueen lab 差異

- Week 2 已會改 `pg_hba` 連線
- RLS 可短練；證照要能口述 policy 概念

## 學完驗收

- [ ] 能畫安全五層（到 RLS）
- [ ] 能說 scram vs trust 差異
- [ ] 能解釋 RLS 為何表權限不夠
