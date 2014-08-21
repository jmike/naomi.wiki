Database represent an RDBMS

##### Methods

* constructor(options)
* [connect([callback])](#connectcallback---promise)
* [disconnect([callback])](#disconnectcallback---promise)
* [query(sql, [params], [options], [callback])](#querysql-params-options-callback---promise)
* [hasTable(tableName)](#hastabletablename---boolean)
* [getTableMeta(tableName)](#gettablemetatablename---object--null)
* extend(tableName, customProperties)

##### Events

* connect
* ready
* disconnect

***

### #connect([callback]) -> Promise 

Attempts to connect to the database, using the connection properties specified at construction time.

##### Example
```
db.connect().then(function () {
  // connection established
}).catch(function (err) {
  console.error(err);
});
```

***

### #disconnect([callback]) -> Promise

Gracefully closes any open connection(s) to the database.
_Please note: the database will become practically useless after calling this method._

##### Example
```
db.disconnect().then(function () {
  // connection closed
}).catch(function (err) {
  console.error(err);
});
```

***

### #query(sql, [params], [options], [callback]) -> Promise

Runs the given SQL query to the database. Returns a promise resolving to the query results.

##### Parameters

1. sql - {string} a parameterized SQL statement.
2. params - {Array} **optional** array of parameter values.
3. options - {object} **optional** query options.
4. callback - {function} **optional** callback function, e.g. function(err, records) {}.

##### Example
```
var sql = 'SELECT * FROM accounts WHERE id = ? OR age > ?;',
  params = [1, 18];

db.query(sql, params).then(function (records) {
  if (records.length === 0) {
    // query returned no results
  } else {
    records.forEach(function (r) {
      // do something with record
    });
  }
}).catch(function (err) {
  console.error(err);
});
```

***

### #hasTable(tableName) -> boolean

Indicates whether the designated table exists in database.
_Please note: this method will always return false until the database is ready._

##### Parameters

1. tableName - {String} the name of the table.

##### Example
```
if (db.hasTable('accounts')) {
 // table accounts found in database
}
```

***

### #getTableMeta(tableName) -> object | null

Returns the designated table's metadata.
_Please note: this method will always return null until the database is ready._

##### Parameters

1. tableName - {String} the name of the table.

##### Example
```
var meta = db.getTableMeta('accounts');
```