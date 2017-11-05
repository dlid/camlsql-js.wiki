## SQL AND/OR Test Query #001

1. `SELECT * FROM List1 LIMIT 100`

```
<View>
    <RowLimit>100</RowLimit>
</View>
```

## SQL AND/OR Test Query #002

1. `SELECT * FROM List1 LIMIT 10A0`

```
camlsql.js:914 Uncaught [camlsql] LIMIT value must be a number
```