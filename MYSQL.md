## 🛠️ Fix MySQL Collation Mismatch


---

### 📝 Problem Description
When importing a SQL dump from a modern server (MySQL 8.0+) into an older environment (MySQL 5.7 or MariaDB), the import fails with:
`ERROR 1273 (HY000): Unknown collation: 'utf8mb4_0900_ai_ci'`

### 💻 Shell Solution (CLI)
Use `sed` to perform a global search and replace within the backup file before attempting the import.

```bash
# 1. Replace the modern MySQL 8 collation with a legacy universal one
sed -i 's/utf8mb4_0900_ai_ci/utf8_general_ci/g' DB.sql

# 2. Downgrade the Character Set from 4-byte (utf8mb4) to 3-byte (utf8)
sed -i 's/CHARSET=utf8mb4/CHARSET=utf8/g' DB.sql
```

## 🛠️ Fix MySQL Collation Mismatch 2


---

### 📝 Problem Description
When importing a SQL dump from a modern server (MySQL 8.0+) into an older environment (MySQL 5.7 or MariaDB), the import fails with:
`ERROR 1273 (HY000): Unknown collation: 'utf8mb4_0900_ai_ci'`

### 💻 Shell Solution (CLI)
Use `sed` to perform a global search and replace within the backup file before attempting the import.

```bash
# 1. Replace the modern MySQL 8 collation with a legacy universal one
sed -i 's/utf8mb4_0900_ai_ci/utf8_general_ci/g' DB.sql

# 2. Downgrade the Character Set from 4-byte (utf8mb4) to 3-byte (utf8)
sed -i 's/CHARSET=utf8mb4/CHARSET=utf8/g' DB.sql

