[[Home]] » [[QuerySchema]] » OrderBy Element

The `<GroupBy>` element is created by adding an [[ORDER BY |SQL-Query#order-by]] clause to the SQL Query.

`ORDER BY Field1, Field2 DESC` would give:

```
<OrderBy>
 <FieldRef Name="Field1" />
 <FieldRef Name="Field2" Ascending="FALSE" />
</OrderBy>
```

> Read more: [[OrderBy element (Query)|https://msdn.microsoft.com/en-us/library/office/ms467378.aspx]] on MSDN.

- Implemented in: 0.0.1
