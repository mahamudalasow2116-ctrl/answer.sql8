# WEEK 8 DATABASE ASSIGNMENT

**Name:** Mahamud Abdi  
**Subject:** Database Management  
**Topic:** MySQL Database Backup and Restore

```bash
-- ==========================================
-- QUESTION 1: CREATING A COMPLETE DATABASE BACKUP
-- ==========================================

mysqldump -u root -p sales > sales_backup.sql

-- Explanation:
-- This command creates a complete backup of the sales database.
-- The -u root specifies the MySQL username.
-- The -p prompts for the database password.
-- The backup is saved in sales_backup.sql.
-- Regular backups protect data against accidental loss,
-- system failures, and unexpected disasters.


-- ==========================================
-- QUESTION 2: BACKING UP ALL DATABASES
-- ==========================================

mysqldump -u root -p --all-databases > all_databases_backup.sql

-- Explanation:
-- This command creates a backup of all databases
-- available on the MySQL server.
-- The backup is saved in all_databases_backup.sql.
-- It is useful when migrating servers or protecting
-- multiple databases.


-- ==========================================
-- QUESTION 3: CREATING A DATA-ONLY BACKUP
-- ==========================================

mysqldump -u root -p --no-create-info sales > sales_data_backup.sql

-- Explanation:
-- This command backs up only the data in the sales database.
-- The --no-create-info option excludes table creation statements.
-- The backup is saved in sales_data_backup.sql.
-- It is useful when transferring or restoring data
-- into existing database tables.
```

