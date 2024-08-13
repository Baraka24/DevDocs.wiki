**1. Log in to MySQL as the root user or an admin user:**
```
mysql -u root -p
```
**2. Create the database, Create the user and grant all privileges on the new database and Verify the user and privileges:**
```
-- Create the database
CREATE DATABASE test_db;

-- Create the user 'baraka' with password '123456'
CREATE USER 'baraka'@'localhost' IDENTIFIED BY '123456';

-- Grant all privileges on 'test_db' to the user 'baraka'
GRANT ALL PRIVILEGES ON test_db.* TO 'baraka'@'localhost';

-- Apply the changes
FLUSH PRIVILEGES;

--Verify that the privileges have been correctly granted
SHOW GRANTS FOR 'baraka'@'localhost';
```