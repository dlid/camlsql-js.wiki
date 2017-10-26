[[Home]] .. Examples

## Items created the past 30 days

```
camlsql.prepare(
 "SELECT * FROM [Site Assets] WHERE [Created] >= ?", 
 [
  camlsql.today(-30) 
 ])
 .exec(function(err, result) {
   if (err) { console.error(err); return;}
   console.log("result", result);
 });


```

