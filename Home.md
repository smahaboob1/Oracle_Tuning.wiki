1. Query execution should not start with join operation
2. Create Index on the column which has max number of distinct rows (close to total records in the table)
3. Create Index on the column that has '=' operator in SQL (< or > will return multiple records)
4. Running Sub Query first (if EXISTS is not used)

5. **Case Study 4:** Whenever there is a join operation, 
we have to make sure that the join condition columns used for both the tables should be a primary/unique key 
or should have too many distinct values.

6. **Case Study 5:** There is a hash join operation between the Employees and Departments table. 
Employees table is qualifying for only 11 rows and since Department_id is a primary key in DEPARTMENTS table, 
the join operation should also result in 11 rows. 
However, in this case there is a hash join operation between employees and departments table causing additional time.

7. **Case Study 6:** Whenever there is a exist operator, we have to make sure that the subquery within the exist operator is not accessed 
or executed first. This will result in passing each table row from the outer table inside the exist operator 
and validate the exist condition. The bigger the size of the outer table, more time it is going to take.

8. **Case Study 7:** Whenever there is a column present in the where part of the clause multiple time for a specific table, 
EMPLOYEE_ID in this case, then such a table should be accessed based on the condition which is going to expect 
the least number of rows. In this case, EMPLOYEE_ID IN ( 100,101,102,103,104,105 ) is expecting only 6 rows where as 
EMPLOYEE_ID > 0 is going to access the entire table. 
Hence, in this case the EMPLOYEES table should be accessed using EMPLOYEE_ID IN ( 100,101,102,103,104,105 ).

9. **Case Study 8:** Whenever there is an OR condition both the columns in the OR operator has to be scanned separately using a separate index


Recommendations:
-----------------
1. Use Truncate instead of Delete
2. Use ROWID while deleting duplicate rows
3. Use frequent commit while deleting large amount of data
4. Use count(colume_name) instead of count(*) or count(1)
5. Use where clause instead of Having clause (Except group function)
6. Minimize the lookups in where clause queries
7. Use multi column update while doing updates
8. Always use table aliases in SQL queries
9. Use exists instead of IN
10. Use NOT exists instead of NOT IN
11. Use EXISTS in place of DISTINCT for two or three table joins
12. Avoid functions on indexed columns in where clause
13. Use IN in place of OR in WHERE clause filters
14. Avoid IS NULL or IS NOT NULL on Indexed columns
15. USe >0 in place of !=0
16. Using Oracle hints like /*+ APPEND PARALLEL NOCACHE.....*/


**HINTS**
**--------**
http://psoug.org/reference/hints.html
