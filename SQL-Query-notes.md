This is just a little reminder page to list SQL query possibilities and what should work.


```
SELECT * FROM List WHERE Field1 = ? AND Field2 = ?
SELECT * FROM List WHERE (Field1 = ? AND Field2 = ?)
SELECT * FROM List WHERE (Field1 = ? AND Field2 = ?) OR Field2 = ?
SELECT * FROM List WHERE (Field1 = ? AND Field2 = ?) OR Field2 = ?
SELECT * FROM List WHERE (Field1 = ? AND Field2 = ?) OR (Field2 = ?)
SELECT * FROM List WHERE Field1 = ? AND Field2 = ? OR (Field2 = ?)
SELECT * FROM List WHERE Field1 = ? AND (Field2 = ? OR Field2 = ?)
```