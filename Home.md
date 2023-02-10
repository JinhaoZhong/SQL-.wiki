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