# 🛠️ Fix MySQL Collation Mismatch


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

# 🛠️ Create a new user and give permission to particular DB


---

```bash
# CREATE USER 'username'@'%' IDENTIFIED BY 'password';

# GRANT ALL PRIVILEGES ON dbname.* TO 'username'@'%';
```

# 🛠️ Mysql Dump database

---

```bash
# mysqldump -p3306 -h hostname -u dbuser -pPassword --ssl-ca=/app/DigiCertGlobalRootCA.crt.pem dbname > export.sql
  Eg:: mysqldump -p3306 -h mysql-caa-prod.mysql.database.azure.com -u dbcaaadminprod -p4T#R1e#7VC#vuC0 --ssl-ca=/app/DigiCertGlobalRootCA.crt.pem caa_prod_qatar > /app/new_db.sql
```