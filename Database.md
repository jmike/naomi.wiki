Database represent an RDBMS

##### Methods

* constructor(options)
* connect([callback])
* disconnect([callback])
* query(sql, [params], [options], [callback])
* hasTable(tableName)
* getTableMeta(tableName)
* extend(tableName, customProperties)

##### Events

* connect
* ready
* disconnect

###<a name="head1234"></a>\#connect([callback]) -> Promise 

Attempts to connect to the database, using the connection properties specified at construction time.

##### Example
```
db.connect().then(function () {
  // connection established
}).catch(function (err) {
  console.error(err);
});
```
##### Example #2 (using optional callback)
```
db.connect(function (err) {
  if (err) {
    console.error(err);
    return;
  }

  // connection established
});
```