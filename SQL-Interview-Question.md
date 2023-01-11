1. What is CTE
2. Difference between SP and Function
3. Explain Joins
4. Indexes in SQL Server
5. How to optimize s Store Procedure or SQL Query
- Use set nocount on eg row affected will not print
- specify columns names instead of using *
- Use schema name before objects or table name
- Do not use dynamic queries. they are vulnerable to SQL injection
- Use Exists() instead of count()
- Use Transaction when required only
6. How to get the Nth highest salary of an employee?
- select top 1 salary from (select distinct top N salary from tbl order by salary DESC)result order by salary
7. What are ACID properties?
- Atomicity: Each transaction is all or nothing
- Consistency: Data should be valid according to all defined rules or constraints eg: integer data should goes in to int columns
- Isolation: Transaction doesn't affect each other
- Durability: Committed data would not be lost, even after power failure.
