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

10. **Case Study 9:** The use_concat hint requests that a union all execution plan be used for all OR conditions in the query, rewriting the query into multiple queries. The use_concat hint is commonly invoked when a SQL query has OR conditions in the where clause.

Whenever there is an OR condition both the columns in the OR operator has to be scanned separately using separate index. This is accomplished by INDEX_JOIN hint. Index EMP_DEPARTMENT_IX will scan E.DEPARTMENT_ID = 10 and expect one row. Similarly, Index EMP_EMP_ID_PK will scan for E.EMPLOYEE_ID = 101 and expect 1 row again. These two rows will further be given for join operation with the department's table.

11. **Case Study 10:** In this case E.JOB_ID='ST_MAN' will be accessed using INDEX EMP_JOB_IX and E.DEPARTMENT_ID = 100 will be accessed using INDEX EMP_DEPARTMENT_IX separatley and a view will be created out of these which is the index$_join$001. THis view then performs a join operation with the departments table. There is a btree index access path rather then bitmpat conversion which we have seen in INDEX_COMBINE hint.

12. **Case Study 11:** When dealing with co-related subqueries, make sure that the co-related subquery is not executed first. THis will make all the rows from the outer table to be passed in as an arguemnt to the co-related subquery. The simple resolution is to pass less and less number of row values inside the co-related subquery.

13. **Case Study 12:** Use the fundamental approach always and start with such a column in the where part of the clause which qulaifies for the east number of rows. In this case, E.EMPLOYEE_ID IN ( SELECT MANAGER_ID FROM DEPARTMENTS D2 WHERE DEPARTMENT_ID=10 ) is going to qualify for only one row i.e. E.EMPLOYEE_ID = 200 since EMPLOYEE_ID in EMPLOYEES is a primary key. later join of EMPLOYEES table with DEPARTMENTS table is also going to qualify for only one row as DEPARMENT_ID is a primary key in DEPARTMENTS tables. Same is applicable for join operations on JOBS, LOCATIONS and COUNTRIES table.

Always use the exist operator in the end.


14. **Case Study 13:** When dealing with merge join cartesian in execution plan, check whether the tables are joined using a common condition. If there is no join condition between two tables mentioned, then the merge join cartesian cannot be avoided. 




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

http://psoug.org/reference/hints.html


**EXPLAIN PLAN**

SELECT /*+ GATHER_PALN_STATISTICS */ 
           "PERSONID",
           "POSITIONID",
           "COMPANY"
       FROM
           "DEPT" "T1"
       WHERE
           "POSITIONID" = :1
           AND "COMPANY" = :2
               AND "POSITIONID" = :3
                   AND "COMPANY" = :4


select * from table(dbms_xplan.display_cursor(format=>'ALLSTATS LAST +PEEKED_BINDS +cost +bytes +outline'));
