# Lesson 8 — Creating and Managing Database Objects

> **Student.pdf：** p.141–180  
> **整理：** McQueen｜2026-08-28

## 本章在講什麼

Role／User、Tablespace、Database、Schema、**GRANT 三關**、`search_path`、ownership。

## 教材視覺輔助（Student.pdf 擷圖）

### Object Hierarchy（p.143）

![Object Hierarchy](lesson_images/L08/p143_object_hierarchy.png)

Cluster → Database → Schema → Table/Index… 層級關係。

### Tablespaces（p.150）

![Tablespaces](lesson_images/L08/p150_tablespaces.png)

`pg_default` / `pg_global`；symlink → 實體目錄 → DB OID。

### Schema Search Path（p.175）

![Search Path](lesson_images/L08/p175_search_path.png)

未寫 schema 時，`search_path` 決定去哪找表。

## 重點整理

### Role vs User

- Postgres 本質是 **role**；`LOGIN` 的 role 常叫 user
- `CREATE ROLE` / `GRANT` / 預定義 role（如 `pg_read_all_data`）

### GRANT 三關（常考）

1. `GRANT CONNECT ON DATABASE …`
2. `GRANT USAGE ON SCHEMA …`
3. `GRANT SELECT/INSERT/… ON TABLE …`

### Tablespace

- 用途：熱冷資料分磁碟
- `DROP TABLESPACE` 前必須為空
- 與 Lesson 2 的 `pg_tblspc` 目錄對應

### Schema

- 同 DB 多 user 各建 `items` 不撞名
- 第三方 extension 放獨立 schema，少擠 `public`

## 與 McQueen lab 差異

- Week 2 已做 CRUD；**role／GRANT／tablespace 尚未當主線**
- 證照與客戶權限題高機率出這章

## 學完驗收

- [ ] 能畫 object hierarchy
- [ ] 能口述 GRANT 三關
- [ ] 能解釋 `search_path` 與 schema 命名空間
