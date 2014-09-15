> [Wiki](Home) ▸ [[API Reference]] ▸ **Database**

A detailed description of the Database class, part of the Naomi ORM.

## Table of Contents

* [Methods](#wiki-methods)
  * [constructor(config)](#wiki-constructor)
  * [connect([callback])](#wiki-connect)
  * [disconnect([callback])](#wiki-disconnect)
  * [query(sql, [params], [options], [callback])](#wiki-query)
  * [hasTable(tableName)](#wiki-hasTable)
  * [getTableMeta(tableName)](#wiki-getTableMeta)
  * [extend(tableName, [customProperties])](#wiki-extend)
* [Events](#wiki-events)
  * [connect](#wiki-connect-event)
  * [ready](#wiki-ready-event)
  * [disconnect](#wiki-disconnect-event)

## Methods

#### <a name="constructor" href="#wiki-constructor">#</a>constructor(config) -> Database

Constructs a new Database instance.
Please don't use this constructor directly, use [naomi#create](https://github.com/jmike/naomi/wiki/naomi/create) instead.

#### <a name="connect" href="#wiki-connect">#</a>connect([callback]) -> Promise 

Attempts to connect to the database server, using the connection properties specified at construction time.

###### Example

```javascript
db.connect().then(function () {
  // connection established
}).catch(function (err) {
  console.error(err);
});
```

#### <a name="disconnect" href="#wiki-disconnect">#</a>disconnect([callback]) -> Promise

Gracefully closes any open connection(s) to the database server.
Please note: the database will become practically useless after calling this method.

###### Example

```javascript
db.disconnect().then(function () {
  // connection closed
}).catch(function (err) {
  console.error(err);
});
```

#### <a name="query" href="#wiki-query">#</a>query(sql, [params], [options], [callback]) -> Promise

Runs the given SQL query to the database. Returns a promise resolving to the query results.

###### Parameters

1. sql - {string} a parameterized SQL statement.
2. params - {Array} **optional** array of parameter values.
3. options - {object} **optional** query options.
4. callback - {function} **optional** callback function, e.g. function(err, records) {}.

###### Example

```javascript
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

#### <a name="hasTable" href="#wiki-hasTable">#</a>hasTable(tableName) -> boolean

Indicates whether the designated table exists in database.
_Please note: this method will always return false until the database is ready._

###### Parameters

1. tableName - {String} the name of the table.

###### Example

```javascript
if (db.hasTable('accounts')) {
 // table accounts found in database
}
```

#### <a name="getTableMeta" href="#wiki-getTableMeta">#</a>getTableMeta(tableName) -> object | null

Returns the designated table's metadata.
_Please note: this method will always return null until the database is ready._

###### Parameters

1. tableName - {String} the name of the table.

###### Example

```javascript
var meta = db.getTableMeta('accounts');
```

#### <a name="extend" href="#wiki-extend">#</a>extend(tableName, [customProperties]) -> [Table](https://github.com/jmike/naomi/wiki/Table)

Returns a new [Table](https://github.com/jmike/naomi/wiki/Table), extended with the given properties and methods.
_Please note: this function will not create a new table on database - it will merely reference an existing one._

###### Parameters

1. name - {String} the name of the table in database.
2. customProperties - {Object} **optional** custom properties and methods.

###### Example

```javascript
var accounts = db.extend('accounts', {

  getAccountProducts: function (accountId) {
    var sql = 'SELECT * FROM accounts LEFT OUTER JOIN products ON product.account_id = accounts.id AND accounts.id = ?',
      params = [accountId];

    return this.query(sql, params);
  }

});
```

## Events

#### <a name="connect-event" href="#wiki-connect-event">@</a>connect

#### <a name="ready-event" href="#wiki-ready-event">@</a>ready

#### <a name="disconnect-event" href="#wiki-disconnect-event">@</a>disconnect