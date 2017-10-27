[[Home]] # Executing

camlsql has a small function that will attempt to execute the query.

It will require you to have the SharePoint scripts included, and the current Client Context will be used.

```
 camlsql.prepare("SELECT * FROM [List1]")
  .exec(function(err, result) {

  });

```

```
 exec([options, ]callbackFunction);
```

## Options

- `viewScope` - TBD
- `pagingInfo` - TBD