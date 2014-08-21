Database represent an RDBMS

##### Methods

* constructor(options)
* [connect([callback])](#connectcallback---promise)
* disconnect([callback])
* query(sql, [params], [options], [callback])
* hasTable(tableName)
* getTableMeta(tableName)
* extend(tableName, customProperties)

##### Events

* connect
* ready
* disconnect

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
##### Example #2 (using optional callback function)
```
db.connect(function (err) {
  if (err) {
    console.error(err);
    return;
  }

  // connection established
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
