# CREATE and INSERT



## 1\. CREATE

**Use:** creates a database or a database object, such as a table.

### Create a database

```sql
CREATE DATABASE DatabaseName;
```

### Create a table

```sql
CREATE TABLE TableName (
    ColumnName1 Datatype(Size),
    ColumnName2 Datatype(Size)
);
```

Example:

```sql
CREATE TABLE Book (
    BookID INT,
    Title VARCHAR(100),
    Price DECIMAL(6,2),
    PublishedOn DATE
);
```

### Datatypes

|Datatype|Stores|Example value|
|-|-|-|
|`INT`|Whole numbers|`25`|
|`DECIMAL(p,s)`|`p` digits in total, `s` of them after the point|`249.50`|
|`CHAR(n)`|Fixed-length text|`'AB123'`|
|`VARCHAR(n)`|Variable-length text|`'Hello'`|
|`DATE`|Date, as `YYYY-MM-DD`|`'2024-03-15'`|
|`TIME`|Time, as `hh:mm:ss`|`'14:30:00'`|
|`DATETIME`|Date and time|`'2024-03-15 14:30:00'`|
|`BIT`|0, 1 or `NULL`|`1`|
|`BINARY(n)`, `VARBINARY(n)`|Binary data|`0x4A`|

```

## 2\. INSERT

**Use:** adds new records to a table.

### a) With column names

```sql
INSERT INTO Book (BookID, Title, Price, PublishedOn)
VALUES (1, 'Sample Title', 150.00, '2020-01-10');
```

The columns can be listed in any order, as long as the values follow the same order:

```sql
INSERT INTO Book (Title, BookID)
VALUES ('Reordered', 2);
```

Columns that you leave out get `NULL` in a table like this one.

### b) Without column names

```sql
INSERT INTO Book
VALUES (3, 'Another Title', 320.75, '2021-06-05');
```

Give a value for every column, in the table's order.

### c) With NULL

```sql
INSERT INTO Book
VALUES (4, 'No Price Yet', NULL, NULL);
```

## 3\. Common mistakes

* Writing `'NULL'` in quotes. That is text, not a missing value.
* Forgetting quotes around text and dates.
* Writing a date in the wrong order. Use `YYYY-MM-DD`.
* Giving a different number of columns and values.
* Leaving out column names and then skipping a value.


### CREATE

1. What is the largest value a `DECIMAL(4,2)` column can hold? Can it store a CPI of `10`? Of `100`?
2. A column is `DECIMAL(5,2)`. What happens to `99.999`? What about `999.999`?
3. Why is a mobile number stored as `CHAR(10)` and not `INT`? Give two reasons.
4. `'Ahm'` is stored in `CHAR(50)` and in `VARCHAR(50)`. How many bytes does each use?
5. You run the same `CREATE TABLE` statement twice. What happens the second time, and are existing rows affected?
6. A table is created with `SELECT \* INTO ... WHERE 1 = 2`. How many columns and rows does it have?
7. You run the same `SELECT ... INTO BookCopy` twice. Does the second run add more rows?

### INSERT

8. You run the same `INSERT` three times on a table from section 1. How many rows are added?
9. What is the difference between `NULL`, `'NULL'`, `''` and `0`?
10. `INSERT INTO Book VALUES (7, 'Short');` Why does this fail, and how can you fix it in two ways?
11. A column is `VARCHAR(5)`. What happens when you insert `'Database'`?
12. You swap the `BookID` and `Title` values but not the column names. What happens? What if you swap `BookID` and `Price`?
13. After inserting `123` into a `DECIMAL(5,2)` column, what does `SELECT` show?
14. Three rows have prices `100`, `NULL` and `200`. What do `COUNT(\*)`, `COUNT(Price)` and `AVG(Price)` return?
15. After inserting a row with a `NULL` price, why does `WHERE Price = NULL` not find it?

### Challenge tasks

16. Create a table for a library member using at least four different datatypes. Insert rows with and without column names.
17. Make an empty copy of `Book`, then fill it with only the books published after `'2020-12-31'`.
18. Insert a row in which every column except the ID is unknown, in two different ways.

