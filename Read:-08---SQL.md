## SQL(Structured Query Language)

It is a language that lets technical and non-technical users manipulate, change data from a database. These databases give you a safe/scalable storage for websites and apps.

**Relational Databases**
This database represents a collection of related tables that have a fixed # of columns and any # of rows. Columns are properties and rows are instances.

**SELECT**

To get data from a SQL database, write _SELECT_ statements(queries). A query is a statement that declares the data you're looking for, where to find it, and transform the data. 

Syntax:  
`SELECT column(properties), … 
FROM mytable;`
To select all the columns, simply just add the *. `SELECT *`

**WHERE**

If you had a table with a lot of rows, it is best to use _WHERE_.  It filters results that are returned and is applied to the rows of data by checking a column to see if it should be included in the results.

Syntax for data using numbers: 

`SELECT column FROM table WHERE ____ BETWEEN ___ AND ____;` More useful operators [here](https://sqlbolt.com/lesson/select_queries_with_constraints).

Syntax for data using strings:
Strings must be in quotations. [Here are more operators for strings.](https://sqlbolt.com/lesson/select_queries_with_constraints_pt_2)

`SELECT * FROM table WHERE ____ LIKE "____";`  [Here are more operators for strings.](https://sqlbolt.com/lesson/select_queries_with_constraints_pt_2)

**DISTINCT** 

`SELECT DISTINCT column FROM table` It selects a specific data.

**ORDER BY**

`ORDER BY column ASC/DESC` Lets you sort your results my columns in ascendings/descending order.

`LIMIT num_limit OFFSET num_offset;` We can use _LIMIT_ to reduce the rows that return and _OFFSET_ to specify where you begin 



