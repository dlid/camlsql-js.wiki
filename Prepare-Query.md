[[Home]] » Prepare Query

# Prepare Query

To create a new camlsql-js query you have two options. You can create it as usual like this:

```var query = new camlsql(SQL_QUERY, PARAMETERS);```

Or, if you know ECMAScript 5 will be [supported](http://kangax.github.io/compat-table/es5/#ie11) by your users you can  use the prepare statement (this will use the ECMA 5 [Function.prototype.bind](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/bind) method)

```var query = camlsql.prepare(SQL_QUERY, PARAMETERS);```

-----------------

Continue Reading: [[SQL Query]] and [[Parameters]]
