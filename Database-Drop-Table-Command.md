# Database Drop Table Command

This is the page to retrieve the droptable command. Use this when you need to drop all the tables in your database project. Please use this carefully as all the tables in the database will be wiped out.

### Instructions

1. Open MySQL Workbench
2. Double-click on the database schema that you wish to drop to make it active (You will notice the database schema selected will become bold)
3. Open a new query tab
4. Copy and paste the code below and execute the query to drop all the tables in the database

<pre>
SET FOREIGN_KEY_CHECKS = 0;
SET GROUP_CONCAT_MAX_LEN=32768;
SET @tables = NULL;
SELECT GROUP_CONCAT('`', table_name, '`') INTO @tables
  FROM information_schema.tables
  WHERE table_schema = (SELECT DATABASE());
SELECT IFNULL(@tables,'dummy') INTO @tables;

SET @tables = CONCAT('DROP TABLE IF EXISTS ', @tables);
PREPARE stmt FROM @tables;
EXECUTE stmt;
DEALLOCATE PREPARE stmt;
SET FOREIGN_KEY_CHECKS = 1;
</pre>