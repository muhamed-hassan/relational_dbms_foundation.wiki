![217624](https://github.com/user-attachments/assets/78c902cf-38cb-4c1b-acbd-db309204ad0f)

Data limiting refers to the process of restricting the number of rows returned by a query. This is particularly useful when dealing with large datasets, implementing pagination, or optimizing query performance by reducing the amount of data transferred. Different SQL database systems employ various clauses to achieve this.

***
***

# MySQL Server:

Use `LIMIT` clause.

Used from: `LIMIT <row_count> [OFFSET <starting_point>];`

**row_count:** This required parameter specifies the maximum number of rows to return.

**OFFSET (optional):** This parameter specifies the starting point of the rows that will be returned, as its index. If omitted, it defaults to 0, meaning the results start from the first row. 

# SQL Server:

Used form:

```
SELECT TOP number|percent <field_1>, <field_2>, .., <field_N>
FROM   <table>
WHERE  <condition>;
```