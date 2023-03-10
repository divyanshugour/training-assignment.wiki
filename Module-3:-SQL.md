# MySQL DataTypes

MySQL has all essential SQL numeric data types. These data types can include the exact numeric data types (For example, integer, decimal, numeric, etc.), as well as the approximate numeric data types (For example, float, real, and double precision). It also supports BIT datatype to store bit values. In MySQL, numeric data types are categories into two types, either signed or unsigned except for bit data type.

Data Type Syntax | Description
-- | --
TINYINT | It is a very small integer that can be signed or unsigned. If signed, the allowable range is from -128 to 127. If unsigned, the allowable range is from 0 to 255. We can specify a width of up to 4 digits. It takes 1 byte for storage.
SMALLINT | It is a small integer that can be signed or unsigned. If signed, the allowable range is from -32768 to 32767. If unsigned, the allowable range is from 0 to 65535. We can specify a width of up to 5 digits. It requires 2 bytes for storage.
MEDIUMINT | It is a medium-sized integer that can be signed or unsigned. If signed, the allowable range is from -8388608 to 8388607. If unsigned, the allowable range is from 0 to 16777215. We can specify a width of up to 9 digits. It requires 3 bytes for storage.
INT | It is a normal-sized integer that can be signed or unsigned. If signed, the allowable range is from -2147483648 to 2147483647. If unsigned, the allowable range is from 0 to 4294967295. We can specify a width of up to 11 digits. It requires 4 bytes for storage.
BIGINT | It is a large integer that can be signed or unsigned. If signed, the allowable range is from -9223372036854775808 to 9223372036854775807. If unsigned, the allowable range is from 0 to 18446744073709551615. We can specify a width of up to 20 digits. It requires 8 bytes for storage.
FLOAT(m,d) | It is a floating-point number that cannot be unsigned. You can define the display length (m) and the number of decimals (d). This is not required and will default to 10,2, where 2 is the number of decimals, and 10 is the total number of digits (including decimals). Decimal precision can go to 24 places for a float type. It requires 2 bytes for storage.
DOUBLE(m,d) | It is a double-precision floating-point number that cannot be unsigned. You can define the display length (m) and the number of decimals (d). This is not required and will default to 16,4, where 4 is the number of decimals. Decimal precision can go to 53 places for a double. Real is a synonym for double. It requires 8 bytes for storage.
DECIMAL(m,d) | An unpacked floating-point number that cannot be unsigned. In unpacked decimals, each decimal corresponds to one byte. Defining the display length (m) and the number of decimals (d) is required. Numeric is a synonym for decimal.
BIT(m) | It is used for storing bit values into the table column. Here, M determines the number of bit per value that has a range of 1 to 64.
BOOL | It is used only for the true and false condition. It considered numeric value 1 as true and 0 as false.
BOOLEAN | It is Similar to the BOOL.

<p style="color: rgb(51, 51, 51); font-family: inter-regular, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: justify; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">This data type is used to represent temporal values such as date, time, datetime, timestamp, and year. Each temporal type contains values, including zero. When we insert the invalid value, MySQL cannot represent it, and then zero value is used.</p><p style="color: rgb(51, 51, 51); font-family: inter-regular, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: justify; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">The following table illustrates all date and time data types that support in MySQL:</p>

Data Type Syntax | Maximum Size | Explanation
-- | -- | --
YEAR[(2\|4)] | Year value as 2 digits or 4 digits. | The default is 4 digits. It takes 1 byte for storage.
DATE | Values range from '1000-01-01' to '9999-12-31'. | Displayed as 'yyyy-mm-dd'. It takes 3 bytes for storage.
TIME | Values range from '-838:59:59' to '838:59:59'. | Displayed as 'HH:MM:SS'. It takes 3 bytes plus fractional seconds for storage.
DATETIME | Values range from '1000-01-01 00:00:00' to '9999-12-31 23:59:59'. | Displayed as 'yyyy-mm-dd hh:mm:ss'. It takes 5 bytes plus fractional seconds for storage.
TIMESTAMP(m) | Values range from '1970-01-01 00:00:01' UTC to '2038-01-19 03:14:07' TC. | Displayed as 'YYYY-MM-DD HH:MM:SS'. It takes 4 bytes plus fractional seconds for storage.

<p style="color: rgb(51, 51, 51); font-family: inter-regular, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: justify; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">The string data type is used to hold plain text and binary data, for example, files, images, etc. MySQL can perform searching and comparison of string value based on the pattern matching such as LIKE operator, Regular Expressions, etc.</p><p style="color: rgb(51, 51, 51); font-family: inter-regular, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: justify; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">The following table illustrates all string data types that support in MySQL:</p>

Data Type Syntax | Maximum Size | Explanation
-- | -- | --
CHAR(size) | It can have a maximum size of 255 characters. | Here size is the number of characters to store. Fixed-length strings. Space padded on the right to equal size characters.
VARCHAR(size) | It can have a maximum size of 255 characters. | Here size is the number of characters to store. Variable-length string.
TINYTEXT(size) | It can have a maximum size of 255 characters. | Here size is the number of characters to store.
TEXT(size) | Maximum size of 65,535 characters. | Here size is the number of characters to store.
MEDIUMTEXT(size) | It can have a maximum size of 16,777,215 characters. | Here size is the number of characters to store.
LONGTEXT(size) | It can have a maximum size of 4GB or 4,294,967,295 characters. | Here size is the number of characters to store.
BINARY(size) | It can have a maximum size of 255 characters. | Here size is the number of binary characters to store. Fixed-length strings. Space padded on the right to equal size characters.(introduced in MySQL 4.1.2)
VARBINARY(size) | It can have a maximum size of 255 characters. | Here size is the number of characters to store. Variable-length string.(introduced in MySQL 4.1.2)
ENUM | It takes 1 or 2 bytes that depend on the number of enumeration values. An ENUM can have a maximum of 65,535 values. | It is short for enumeration, which means that each column may have one of the specified possible values. It uses numeric indexes (1, 2, 3…) to represent string values.
SET | It takes 1, 2, 3, 4, or 8 bytes that depends on the number of set members. It can store a maximum of 64 members. | It can hold zero or more, or any number of string values. They must be chosen from a predefined list of values specified during table creation.


# MySQL Database

### MySQL Create Database

A database is used to store the collection of records in an organized form. It allows us to hold the data into tables, rows, columns, and indexes to find the relevant information frequently. We can access and manage the records through the database very easily.

     mysql> CREATE DATABASE employeesdb;

     mysql> SHOW CREATE DATABASE employeedb;    

     mysql> SHOW DATABASES;   

     mysql> USE emplyeedb;   

### MySQL Select Database

SELECT Database is used in MySQL to select a particular database to work with. This query is used when multiple databases are available with MySQL Server.

     USE database_name;  

     USE customers;

### MySQL Show Databases

When we work with the MySQL server, it is a common task to show or list the databases, displaying the table from a particular database, and information of user accounts and their privileges that reside on the server. In this article, we are going to focus on how to list databases in the MySQL server.

We can list all the databases available on the MySQL server host using the following command, as shown below:

     mysql> SHOW DATABASES;  

### MySQL Drop Database

<p style="color: rgb(51, 51, 51); font-family: inter-regular, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: justify; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">We can drop an existing database in MySQL by using the DROP DATABASE statement with the below syntax:</p><div class="codeblock" style="border: 1px solid rgb(213, 221, 198); width: 757.003px; background-color: rgba(214, 189, 189, 0.3); margin-bottom: 8px; padding: 10px 0px 16px; color: rgb(51, 51, 51); font-family: inter-regular, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: justify; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="dp-highlighter" style="width: 730px; overflow: scroll hidden; padding-top: 0px; margin: 8px 0px !important;"><div class="bar" style="padding-left: 45px;"><div class="tools"><a href="https://www.javatpoint.com/mysql-drop-database#" onclick="dp.sh.Toolbar.Command('ViewSource',this);return false;" style="color: green; text-decoration: none; background: 0px 0px; border: none; padding: 0px; margin: 0px;"></a><a href="https://www.javatpoint.com/mysql-drop-database#" onclick="dp.sh.Toolbar.Command('PrintSource',this);return false;" style="color: green; text-decoration: none; background: 0px 0px; border: none; padding: 0px; margin: 0px;"></a><a href="https://www.javatpoint.com/mysql-drop-database#" onclick="dp.sh.Toolbar.Command('About',this);return false;" style="color: green; text-decoration: none; background: 0px 0px; border: none; padding: 0px; margin: 0px;"></a></div></div><ol start="1" class="dp-sql" style="margin: 0px; padding: 0px; border: none;"><li class="alt" style="width: 730px; margin: 4px 0px 0px; padding: 0px 3px 0px 10px !important; border: none; line-height: 25px; color: rgb(0, 0, 0);"><span style="margin: 0px; padding: 0px; border: none; color: rgb(0, 0, 0); background-color: inherit;"><span class="keyword" style="margin: 0px; padding: 0px; border: none; color: rgb(0, 102, 153); background-color: inherit; font-weight: 700;">DROP</span><span style="margin: 0px; padding: 0px; border: none; color: rgb(0, 0, 0); background-color: inherit;"> </span><span class="keyword" style="margin: 0px; padding: 0px; border: none; color: rgb(0, 102, 153); background-color: inherit; font-weight: 700;">DATABASE</span><span style="margin: 0px; padding: 0px; border: none; color: rgb(0, 0, 0); background-color: inherit;"> [IF EXISTS] database_name;    </span></span></li></ol></div></div><p style="color: rgb(51, 51, 51); font-family: inter-regular, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: justify; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">In MySQL, we can also use the below syntax for deleting the database. It is because the<span> </span><strong style="font-family: inter-bold, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-weight: 700;">schema</strong><span> </span>is the synonym for the database, so we can use them interchangeably.</p><div class="codeblock" style="border: 1px solid rgb(213, 221, 198); width: 757.003px; background-color: rgba(214, 189, 189, 0.3); margin-bottom: 8px; padding: 10px 0px 16px; color: rgb(51, 51, 51); font-family: inter-regular, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: justify; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="dp-highlighter" style="width: 730px; overflow: scroll hidden; padding-top: 0px; margin: 8px 0px !important;"><div class="bar" style="padding-left: 45px;"><div class="tools"><a href="https://www.javatpoint.com/mysql-drop-database#" onclick="dp.sh.Toolbar.Command('ViewSource',this);return false;" style="color: green; text-decoration: none; background: 0px 0px; border: none; padding: 0px; margin: 0px;"></a><a href="https://www.javatpoint.com/mysql-drop-database#" onclick="dp.sh.Toolbar.Command('PrintSource',this);return false;" style="color: green; text-decoration: none; background: 0px 0px; border: none; padding: 0px; margin: 0px;"></a><a href="https://www.javatpoint.com/mysql-drop-database#" onclick="dp.sh.Toolbar.Command('About',this);return false;" style="color: green; text-decoration: none; background: 0px 0px; border: none; padding: 0px; margin: 0px;"></a></div></div><ol start="1" class="dp-sql" style="margin: 0px; padding: 0px; border: none;"><li class="alt" style="width: 730px; margin: 4px 0px 0px; padding: 0px 3px 0px 10px !important; border: none; line-height: 25px; color: rgb(0, 0, 0);"><span style="margin: 0px; padding: 0px; border: none; color: rgb(0, 0, 0); background-color: inherit;"><span class="keyword" style="margin: 0px; padding: 0px; border: none; color: rgb(0, 102, 153); background-color: inherit; font-weight: 700;">DROP</span><span style="margin: 0px; padding: 0px; border: none; color: rgb(0, 0, 0); background-color: inherit;"> </span><span class="keyword" style="margin: 0px; padding: 0px; border: none; color: rgb(0, 102, 153); background-color: inherit; font-weight: 700;">SCHEMA</span><span style="margin: 0px; padding: 0px; border: none; color: rgb(0, 0, 0); background-color: inherit;"> [IF EXISTS] database_name;    </span></span></li></ol></div></div><p style="color: rgb(51, 51, 51); font-family: inter-regular, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: justify; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong style="font-family: inter-bold, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-weight: 700;">Parameter Explanation</strong></p><p style="color: rgb(51, 51, 51); font-family: inter-regular, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: justify; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">The parameter descriptions of the above syntax are as follows:</p>

Parameter | Description
-- | --
database_name | It is the name of an existing database that we want to delete from the server. It should be unique in the MySQL server instance.
IF EXISTS | It is optional. It is used to prevent from getting an error while removing a database that does not exist.



# Table & Views

### MySQL CREATE Table

A table is used to organize data in the form of rows and columns and used for both storing and displaying records in the structure format. It is similar to worksheets in the spreadsheet application. A table creation command requires three things:

* Name of the table
* Names of fields
* Definitions for each field

      CREATE TABLE [IF NOT EXISTS] table_name(  
          column_definition1,  
          column_definition2,  
          ........,  
          table_constraints  
      );  



Parameter | Description
-- | --
database_name | It is the name of a new table. It should be unique in the MySQL database that we have selected. The IF NOT EXIST clause avoids an error when we create a table into the selected database that already exists.
column_definition | It specifies the name of the column along with data types for each column. The columns in table definition are separated by the comma operator. The syntax of column definition is as follows:column_name1 data_type(size) [NULL \| NOT NULL]
table_constraints | It specifies the table constraints such as PRIMARY KEY, UNIQUE KEY, FOREIGN KEY, CHECK, etc.


### MySQL ALTER Table

MySQL ALTER statement is used when you want to change the name of your table or any table field. It is also used to add or delete an existing column in a table.

The ALTER statement is always used with "ADD", "DROP" and "MODIFY" commands according to the situation.

      ALTER TABLE table_name  
      ADD new_column_name column_definition  
      [ FIRST | AFTER column_name ]; 

* table_name: It specifies the name of the table that you want to modify.

* new_column_name: It specifies the name of the new column that you want to add to the table.

* column_definition: It specifies the data type and definition of the column (NULL or NOT NULL, etc).

* FIRST | AFTER column_name: It is optional. It tells MySQL where in the table to create the column. If this parameter is not specified, the new column will be added to the end of the table.

### MySQL Show Tables

The show or list table is very important when we have many databases that contain various tables. Sometimes the table names are the same in many databases; in that case, this query is very useful. We can get the number of table information of a database using the following statement:

      mysql> SHOW TABLES; 

### MySQL Rename Table

Sometimes our table name is non-meaningful, so it is required to rename or change the name of the table. MySQL provides a useful syntax that can rename one or more tables in the current database.

      mysql> RENAME old_table TO new_table; 

### MySQL TRUNCATE Table

The TRUNCATE statement in MySQL removes the complete data without removing its structure. It is a part of DDL or data definition language command. Generally, we use this command when we want to delete an entire data from a table without removing the table structure.

     TRUNCATE [TABLE] table_name;

### MySQL Describe Table

DESCRIBE means to show the information in detail. Since we have tables in MySQL, so we will use the DESCRIBE command to show the structure of our table, such as column names, constraints on column names, etc. The DESC command is a short form of the DESCRIBE command. Both DESCRIBE and DESC command are equivalent and case sensitive.

      {DESCRIBE | DESC} table_name;  

### MySQL DROP Table

MYSQL uses a Drop Table statement to delete the existing table. This statement removes the complete data of a table along with the whole structure or definition permanently from the database. So, you must be very careful while removing the table because we cannot recover the lost data after deleting it.

     mysql> DROP TABLE  table_name;  
     OR,  
     mysql> DROP TABLE  schema_name.table_name;  

The full syntax of DROP TABLE statement in MySQL is:

      DROP [ TEMPORARY ] TABLE [ IF EXISTS ] table_name [ RESTRICT | CASCADE ];  



Parameter Name | Description
-- | --
TEMPORARY | It is an optional parameter that specifies to delete the temporary tables only.
table_name | It specifies the name of the table which we are going to remove from the database.
IF EXISTS | It is optional, which is used with the DROP TABLE statement to remove the tables only if it exists in the database.
RESTRICT and CASCADE | Both are optional parameters that do not have any impact or effect on this statement. They are included in the syntax for future versions of MySQL.

<br class="Apple-interchange-newline">

### MySQL Temporary Table

MySQL has a feature to create a special table called a Temporary Table that allows us to keep temporary data. We can reuse this table several times in a particular session. It is available in MySQL for the user from version 3.23, and above so if we use an older version, this table cannot be used. This table is visible and accessible only for the current session. MySQL deletes this table automatically as long as the current session is closed or the user terminates the connection. We can also use the [DROP TABLE](https://www.javatpoint.com/mysql-drop-table) command for removing this table explicitly when the user is not going to use it.

      mysql> CREATE TEMPORARY TABLE table_name (  
         column_1, column_2, ..., table_constraints  
      );  

### MySQL Add/Delete Column

A column is a series of cells in a table that may contain text, numbers, and images. Every column stores one value for each row in a table. In this section, we are going to discuss how to add or delete columns in an existing table.

      ALTER TABLE table_name   
          ADD COLUMN column_name column_definition [FIRST|AFTER existing_column]; 

Sometimes, we want to remove single or multiple columns from the table. MySQL allows the ALTER TABLE DROP COLUMN statement to delete the column from the table. The following is the syntax to do this:

      ALTER TABLE table_name  DROP COLUMN column_name; 

### MySQL Show Columns

The following is a syntax to display the column information in a specified table:

      SHOW [EXTENDED] [FULL] {COLUMNS | FIELDS}  
          {FROM | IN} table_name  
          [{FROM | IN} db_name]  
          [LIKE 'pattern' | WHERE expr] 
  
Let's discuss the syntax parameters in detail.

The EXTENDED is an optional keyword to display the information, including hidden columns. MySQL uses hidden columns internally that are not accessible by users.

The FULL is also an optional keyword to display the column information, including collation, comments, and the privileges we have for each column.

The table_name is the name of a table from which we are going to show column information.

The db_name is the name of a database containing a table from which we will show column information.

The LIKE or WHERE clause is used to display only the matched column information in a given table.

### MySQL Rename Column

Sometimes our column name is non-meaningful, so it is required to rename or change the column's name. MySQL provides a useful syntax that can rename one or more columns in the table. Few privileges are essential before renaming the column, such as ALTER and DROP statement privileges.

MySQL can rename the column name in two ways:

* Using the CHANGE statement

      ALTER TABLE table_name   
      CHANGE COLUMN old_column_name new_column_name Data Type;  

* Using the RENAME statement

      ALTER TABLE table_name   
      RENAME COLUMN old_column_name TO new_column_name;  

### MySQL Views

A view is a database object that has no values. Its contents are based on the base table. It contains rows and columns similar to the real table. In MySQL, the View is a virtual table created by a query by joining one or more tables. It is operated similarly to the base table but does not contain any data of its own. The View and table have one main difference that the views are definitions built on top of other tables (or views). If any changes occur in the underlying table, the same changes reflected in the View also.

      CREATE [OR REPLACE] VIEW view_name AS    
      SELECT columns    
      FROM tables    
      [WHERE conditions]; 
   
Parameters:
The view syntax contains the following parameters:

OR REPLACE: It is optional. It is used when a VIEW already exists. If you do not specify this clause and the VIEW already exists, the CREATE VIEW statement will return an error.

view_name: It specifies the name of the VIEW that you want to create in MySQL.

WHERE conditions: It is also optional. It specifies the conditions that must be met for the records to be included in the VIEW.

### MySQL Table Locking

A lock is a mechanism associated with a table used to restrict the unauthorized access of the data in a table. MySQL allows a client session to acquire a table lock explicitly to cooperate with other sessions to access the table's data. MySQL also allows table locking to prevent it from unauthorized modification into the same table during a specific period.

A session in MySQL can acquire or release locks on the table only for itself. Therefore, one session cannot acquire or release table locks for other sessions. It is to note that we must have a TABLE LOCK and SELECT privileges for table locking.

Table Locking in MySQL is mainly used to solve concurrency problems. It will be used while running a transaction, i.e., first read a value from a table (database) and then write it into the table (database).

MySQL provides two types of locks onto the table, which are:

* READ LOCK: This lock allows a user to only read the data from a table.
* WRITE LOCK: This lock allows a user to do both reading and writing into a table.

      mysql> LOCK TABLES table_name [READ | WRITE]; 

      mysql> UNLOCK TABLES;  

### MySQL Account Lock

A lock is a mechanism used to prevent unauthorized modifications into our database. It is essential to the security of our database. In this article, we are going to learn how to use the CREATE USER… ACCOUNT LOCK and ALTER TABLE… ACCOUNT LOCK statements for locking the user accounts in the MySQL server.

      CREATE USER account_name IDENTIFIED BY 'password' ACCOUNT LOCK;

      ALTER USER account_name IDENTIFIED BY 'password' ACCOUNT LOCK;  



### MySQL Account Unlock

If we want to release a lock from the existing user account, we need to use the ALTER USER… ACCOUNT UNLOCK statement as follows:

      ALTER USER [IF EXISTS] user_account_name ACCOUNT UNLOCK;  

# MySQL Queries

### MySQL Constraints

The constraint in MySQL is used to specify the rule that allows or restricts what values/data will be stored in the table. They provide a suitable method to ensure data accuracy and integrity inside the table. It also helps to limit the type of data that will be inserted inside the table. If any interruption occurs between the constraint and data action, the action is failed.

**Types of MySQL Constraints**

Constraints in MySQL is classified into two types:

* Column Level Constraints: These constraints are applied only to the single column that limits the type of particular column data.
* Table Level Constraints: These constraints are applied to the entire table that limits the type of data for the whole table.

      CREATE TABLE new_table_name (  
          col_name1 datatype constraint,  
          col_name2 datatype constraint,  
          col_name3 datatype constraint,  
          .........  
      );  

The following are the most common constraints used in the MySQL:

* NOT NULL
* CHECK
* DEFAULT
* PRIMARY KEY
* AUTO_INCREMENT
* UNIQUE
* INDEX
* ENUM
* FOREIGN KEY

### MySQL INSERT Record

MySQL INSERT statement is used to store or add data in MySQL table within the database. We can perform insertion of records in two ways using a single query in MySQL:

      INSERT INTO table_name ( field1, field2,...fieldN )    
      VALUES    
      ( value1, value2,...valueN );    

### MySQL UPDATE Record

MySQL UPDATE query is a DML statement used to modify the data of the MySQL table within the database. In a real-life scenario, records are changed over a period of time. So, we need to make changes in the values of the tables also. To do so, it is required to use the UPDATE query.

The UPDATE statement is used with the SET and [WHERE clauses](https://www.javatpoint.com/mysql-where). The SET clause is used to change the values of the specified column. We can update single or multiple columns at a time.

      UPDATE table_name     
      SET column_name1 = new-value1,   
              column_name2=new-value2, ...    
      [WHERE Clause]  



Parameter | Descriptions
-- | --
table_name | It is the name of a table in which we want to perform updation.
column_name | It is the name of a column in which we want to perform updation with the new value using the SET clause. If there is a need to update multiple columns, separate the columns with a comma operator by specifying the value in each column.
WHERE Clause | It is optional. It is used to specify the row name in which we are going to perform updation. If we omit this clause, MySQL updates all rows.

<br class="Apple-interchange-newline">

### MySQL DELETE Record

MySQL DELETE statement is used to remove records from the MySQL table that is no longer required in the database. This query in MySQL deletes a full row from the table and produces the count of deleted rows. It also allows us to delete more than one record from the table within a single query, which is beneficial while removing large numbers of records from a table. By using the delete statement, we can also remove data based on conditions.

Once we delete the records using this query, we cannot recover it. Therefore before deleting any records from the table, it is recommended to create a backup of your database. The database backups allow us to restore the data whenever we need it in the future.

      DELETE FROM table_name WHERE condition;  

### MySQL SELECT Record

The SELECT statement in MySQL is used to fetch data from one or more tables. We can retrieve records of all fields or specified fields that match specified criteria using this statement.

      SELECT * FROM tables [WHERE conditions]  
      [GROUP BY fieldName(s)]  
      [HAVING condition]   
      [ORDER BY fieldName(s)]  
      [OFFSET M ][LIMIT N];  



Parameter Name | Descriptions
-- | --
field_name(s) or * | It is used to specify one or more columns to returns in the result set. The asterisk (*) returns all fields of a table.
table_name(s) | It is the name of tables from which we want to fetch data.
WHERE | It is an optional clause. It specifies the condition that returned the matched records in the result set.
GROUP BY | It is optional. It collects data from multiple records and grouped them by one or more columns.
HAVING | It is optional. It works with the GROUP BY clause and returns only those rows whose condition is TRUE.
ORDER BY | It is optional. It is used for sorting the records in the result set.
OFFSET | It is optional. It specifies to which row returns first. By default, It starts with zero.
LIMIT | It is optional. It is used to limit the number of returned records in the result set.

### MySQL Replace

The REPLACE statement in MySQL is an extension of the SQL Standard. This statement works the same as the INSERT statement, except that if an old row matches the new record in the table for a PRIMARY KEY or a UNIQUE index, this command deleted the old row before the new row is added.

The REPLACE command requires one of the two possible actions take place:

* If no matching value is found with the existing data row, then a standard INSERT statement is performed.
* If the duplicate record found, the replace command will delete the existing row and then adds the new record in the table.

      REPLACE [INTO] table_name(column_list)  
      VALUES(value_list);  

### Insert On Duplicate Key Update

The Insert on Duplicate Key Update statement is the extension of the INSERT statement in MySQL. When we specify the ON DUPLICATE KEY UPDATE clause in a SQL statement and a row would cause duplicate error value in a UNIQUE or PRIMARY KEY index column, then updation of the existing row occurs.

      mysql> INSERT INTO tab1 (col1, col2, col3) VALUES (10,20,30) ON DUPLICATE KEY UPDATE col3=col3+1;  
  
      mysql> UPDATE tab1 SET col3=col3+1 WHERE col1=1;  

### MySQL INSERT IGNORE

Insert Ignore statement in MySQL has a special feature that ignores the invalid rows whenever we are inserting single or multiple rows into a table.

Below are the cases where an INSERT IGNORE statement avoids error:

* When we will try to insert a duplicate key where the column of a table has a PRIMARY or UNIQUE KEY constraint.
* When we will try to add a NULL value where the column of a table has a NOT NULL constraint.
* When we will try to insert a record to a partitioned table where the entered values do not match the format of listed partitions.

       INSERT IGNORE INTO table_name (column_names)  
       VALUES ( value_list), ( value_list) .....;  

### Insert Into Select

Sometimes we want to insert data of one table into the other table in the same or different database. It is not very easy to enter these data using the INSERT query manually. We can optimize this process with the use of MySQL INSERT INTO SELECT query. It allows us to populate the MySQL tables quickly. This section will cover the INSERT INTO SELECT command, syntax, and its use cases.

We must consider the following point before using this statement:

* The data types in source and target tables must be the same.
* The existing records in the target table should be unaffected.

The following is the basic syntax that illustrates the use of the INSERT INTO SELECT command in MySQL. If we want to copy all data from one table into another table, we can use the below statement:

      INSERT INTO table_name2  
      SELECT * FROM table_name1  
      WHERE condition;  umn_list)  
      VALUES (value_list);  

# MySQL Indexes

### MySQL Create Index
### MySQL Drop Index
### MySQL Show Indexes
### MySQL Unique Index
### MySQL Clustered Index
### MySQL Clustered vs Non-Clustered Index

# MySQL Clauses

### MySQL WHERE

MySQL WHERE Clause is used with SELECT, INSERT, UPDATE and DELETE clause to filter the results. It specifies a specific position where you have to do the operation.

      WHERE conditions;  

      SELECT *  
      FROM officers  
      WHERE address = 'Mau';  

### MySQL DISTINCT

MySQL DISTINCT clause is used to remove duplicate records from the table and fetch only the unique records. The DISTINCT clause is only used with the SELECT statement.

      SELECT DISTINCT expressions  
      FROM tables  
      [WHERE conditions];  

### MySQL FROM

The MySQL FROM Clause is used to select some records from a table. It can also be used to retrieve records from multiple tables using JOIN condition.

      FROM table1  
      [ { INNER JOIN | LEFT [OUTER] JOIN| RIGHT [OUTER] JOIN } table2  
      ON table1.column1 = table2.column1 ]  

### MySQL ORDER BY

The MYSQL ORDER BY Clause is used to sort the records in ascending or descending order.

      SELECT expressions  
      FROM tables  
      [WHERE conditions]  
      ORDER BY expression [ ASC | DESC ];  

### MySQL GROUP BY

The MYSQL GROUP BY Clause is used to collect data from multiple records and group the result by one or more column. It is generally used in a SELECT statement.

You can also use some aggregate functions like COUNT, SUM, MIN, MAX, AVG etc. on the grouped column.

      SELECT expression1, expression2, ... expression_n,   
      aggregate_function (expression)  
      FROM tables  
      [WHERE conditions]  
      GROUP BY expression1, expression2, ... expression_n;  

### MySQL HAVING

MySQL HAVING Clause is used with GROUP BY clause. It always returns the rows where condition is TRUE.

      SELECT expression1, expression2, ... expression_n,   
      aggregate_function (expression)  
      FROM tables  
      [WHERE conditions]  
      GROUP BY expression1, expression2, ... expression_n  
      HAVING condition;  

# MySQL Privileges

<h3 class="h4" style="line-height: 1.3em; font-family: erdana, helvetica, arial, sans-serif; color: rgb(97, 11, 75); font-size: 17px; font-weight: 500; margin-left: 0px; padding: 0px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: justify; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Privilege Levels</h3><p style="color: rgb(51, 51, 51); font-family: inter-regular, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: justify; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">MySQL supports the following privilege levels:</p>

Privilege Level | Syntax | Descriptions
-- | -- | --
Global | GRANT ALLON *.*TO john@localhost; | It applies to all databases on MySQL server. We need to use *.* syntax for applying global privileges. Here, the user can query data from all databases and tables of the current server.
Database | GRANT ALLON mydb.*TO john@localhost; | It applies to all objects in the current database. We need to use the db_name.* syntax for applying this privilege. Here, a user can query data from all tables in the given database.
Table | GRANT DELETEON mydb.employeesTO john@localhsot; | It applies on all columns in a specified table. We need to use db_name.table_name syntax for assigning this privilege. Here, a user can query data from the given table of the specified database.
Column | GRANT SELECT (col1), INSERT (col1, col2), UPDATE (col2)ON mydb.mytableTO john@localhost; | It applies on a single column of a table. Here, we must have to specify the column(s) name enclosed with parenthesis for each privilege. The user can select one column, insert values in two columns, and update only one column in the given table.
Stored Routine | GRANT EXECUTEON PROCEDURE mydb.myprocedureTO john@localhost; | It applies to stored routines (procedure and functions). It contains CREATE ROUTINE, ALTER ROUTINE, EXECUTE, and GRANT OPTION privileges. Here, a user can execute the stored procedure in the current database.
Proxy | GRANT PROXYON rootTO peter@localhost; | It enables one user to be a proxy for other users.


### MySQL Grant Privilege

MySQL has a feature that provides many control options to the administrators and users on the database. We have already learned how to create a new user using [CREATE USER](https://www.javatpoint.com/mysql-create-user) statement in MySQL server. Now, we are going to learn about grant privileges to a user account. MySQL provides GRANT statements to give access rights to a user account.

      GRANT privilege_name(s)   
      ON object   
      TO user_account_name; 

### MySQL Revoke Privilege

The revoke statement enables system administrators to revoke privileges and roles to the MySQL user accounts so that they cannot use the assigned permission on the database in the past.

REVOKE privilege_name(s)   
ON object   
FROM user_account_name;  

# Control Flow Function

### MySQL IF()
### MySQL IFNULL()
### MySQL NULLIF()
### MySQL CASE
### MySQL IF Statement

# MySQL Conditions

### MySQL AND
### MySQL OR
### MySQL AND OR
### MySQL Boolean
### MySQL LIKE
### MySQL IN
### MySQL ANY
### MySQL Exists
### MySQL NOT
### MySQL Not Equal
### MySQL IS NULL
### MySQL IS NOT NULL
### MySQL BETWEEN

# MySQL Join

### MySQL JOIN
### MySQL Inner Join
### MySQL Left Join
### MySQL Right Join
### MySQL CROSS JOIN
### MySQL SELF JOIN
### MySQL DELETE JOIN
### MySQL Update Join
### MySQL EquiJoin
### MySQL Natural Join
### Left Join vs Right Join
### MySQL Union vs Join

# MySQL Key

### MySQL Unique Key
### MySQL Primary Key
### MySQL Foreign Key
### MySQL Composite Key

# MySQL Triggers

### MySQL Trigger
### MySQL Create Trigger
### MySQL Show Trigger
### MySQL DROP Trigger
### Before Insert Trigger
### After Insert Trigger
### MySQL BEFORE UPDATE Trigger
### MySQL AFTER UPDATE Trigger
### MySQL BEFORE DELETE Trigger
### MySQL AFTER DELETE Trigger

# Aggregate Functions

### MySQL Aggregate Functions
### MySQL count()
### MySQL sum()
### MySQL avg()
### MySQL min()
### MySQL max()
### MySQL GROUP_CONCAT()
### MySQL first()
### MySQL last()

# String functions

