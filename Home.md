# usual sub query  
SELECT column_name [, column_name ]  
FROM table1 [, table2 ]  
WHERE column_name OPERATOR  
   &emsp;&emsp;&emsp;(SELECT column_name [, column_name ]  
   &emsp;&emsp;&emsp;FROM table1 [, table2 ]  
   &emsp;&emsp;&emsp;WHERE condition);  




# ALTER function  
#### add col
ALTER TABLE table_name  
ADD col_name data_type  

#### delete col
ALTER TABLE table_name  
DROP COLUMN column_name  

#### change col data  
ALTER TABLE table_name  
ALTER COLUMN column_name datatype  
or  
ALTER TABLE table_name  
MODIFY COLUMN column_name datatype  

# DATE function  
YEAR(), MONTH(), DAY(), DATOFMONTH(), DATOFWEEK(), DAYOFYEAR(), WEEK(), HOUR(), MINUTE(),SECOND()  
eg: return the day of when does car rescue  
SELECT DAY(rescuedate) FROM rescue  
WHERE ANIMAL ="cat"  
eg: including calculation  
SELECT (rescuedate + 3 DAYS)  
FROM rescue  


# EXTRA
DB-API is Python's standard API for accessing relational databases. It allows you to write a single program that works with multiple kinds of relational databases instead of writing a separate program for each one.

The DB_API  connect constructor creates a connection to the database and returns a Connection Object, which is then used by the various connection methods.

The connection methods are:
The cursor() method, which returns a new cursor object using the connection.  
The commit() method, which is used to commit any pending transaction to the database.  
The rollback() method, which causes the database to roll-back to the start of any pending transaction.  
The close() method, which is used to close a database connection.   

You can use SQL Magic commands to execute queries more easily from Jupyter Notebooks. 
Magic commands have the general format %sql select * from tablename.
Cell magics start with a double %% (percent) sign and apply to the entire cell.
Line magics start with a single % (percent) sign and apply to a particular line in a cell.