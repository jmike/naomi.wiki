> [Wiki](Home) ▸ [[API Reference]] ▸ **Database**

A detailed description of the Database class, part of the Naomi relational database client.

## Table of Contents

* [Quick start](#wiki-quick-start)
* [Methods](#wiki-methods)
  * [connect([callback])](#wiki-connect)
  * [disconnect([callback])](#wiki-disconnect)
  * [query(sql, [params], [options], [callback])](#wiki-query)
  * [beginTransaction([callback])](#wiki-beginTransaction)
  * [hasTable(tableName)](#wiki-hasTable)
  * [getTableMeta(tableName)](#wiki-getTableMeta)
  * [extend(tableName, [customProperties])](#wiki-extend)
* [Events](#wiki-events)
  * [connect](#wiki-connect-event)
  * [ready](#wiki-ready-event)
  * [disconnect](#wiki-disconnect-event)

## Quick start

Create a new Database using the [naomi#create()](https://github.com/jmike/naomi/wiki/naomi#create) method.

```javascript
var db = naomi.create('mysql', {
  host: 'localhost',
  port: 3306,
  user: 'user',
  password: 'password',
  database: 'schema'
});
```

## Methods

### <a name="connect" href="#wiki-connect">#</a>connect([callback]) -> Promise 

Attempts to connect to the database server, using the connection properties specified in naomi#create().

##### Example

```javascript
db.connect()
  .then(function () {
    // connection established
  })
  .catch(function (err) {
    console.error(err);
  });
```

### <a name="disconnect" href="#wiki-disconnect">#</a>disconnect([callback]) -> Promise

Gracefully closes open connection(s) to the database server.

##### Example

```javascript
db.disconnect().then(function () {
  // connection closed
}).catch(function (err) {
  console.error(err);
});
```

##### Notes

* The database instance will become practically useless after calling this method.

### <a name="query" href="#wiki-query">#</a>query(sql, [params], [options], [callback]) -> Promise

Runs the given parameterised SQL query and returns a promise resolving to the query results.

##### Parameters

Name | Type | Description| Notes
:--- | :--- | :--- | :---
sql | string | a parameterized SQL statement | required
params | Array | array of parameter values | optional
options | object | query options | optional
callback | function | callback function | optional

##### Example

```javascript
var sql = 'SELECT * FROM accounts WHERE id = ? OR age > ?;',
  params = [1, 18];

db.query(sql, params)
  .then(function (records) {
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

### <a name="beginTransaction" href="#wiki-beginTransaction">#</a>beginTransaction([callback]) -> Promise

Returns a promise resolving to a new Transaction.

##### Parameters

Name | Type | Description| Notes
:--- | :--- | :--- | :---
callback | function | callback function | optional

##### Example

```javascript
db.beginTransaction()
  .then(function (transaction) {
    // do something with transaction
  }).catch(function (err) {
    console.error(err);
  });
```

### <a name="hasTable" href="#wiki-hasTable">#</a>hasTable(tableName) -> boolean

Indicates whether the designated table exists in database.

##### Parameters

Name | Type | Description| Notes
:--- | :--- | :--- | :---
tableName | string | the name of the table | required

##### Example

```javascript
if (db.hasTable('accounts')) {
 // table accounts found in database
}
```

##### Notes

* This method will always return false until the database emits ready, which effectively means that metadata have been loaded in memory.

### <a name="getTableMeta" href="#wiki-getTableMeta">#</a>getTableMeta(tableName) -> object | null

Returns the designated table's metadata.

##### Parameters

Name | Type | Description| Notes
:--- | :--- | :--- | :---
tableName | string | the name of the table | required

##### Example

```javascript
var meta = db.getTableMeta('account');
```

##### Notes

* This method will always return false until the database emits ready, which effectively means that metadata have been loaded in memory.

### <a name="extend" href="#wiki-extend">#</a>extend(tableName, [customProperties]) -> [Table](https://github.com/jmike/naomi/wiki/Table)

Returns a new [Table](https://github.com/jmike/naomi/wiki/Table), extended with the given properties and methods.

##### Parameters

Name | Type | Description| Notes
:--- | :--- | :--- | :---
tableName | string | the name of the table | required
customProperties | object | custom properties and methods | optional

##### Example

```javascript
var accounts = db.extend('accounts', {

  getAccountProducts: function (accountId) {
    var sql = 'SELECT * FROM accounts LEFT OUTER JOIN products ON product.account_id = accounts.id AND accounts.id = ?',
      params = [accountId];

    return this.query(sql, params);
  }

});
```

##### Notes

* This function will not create a new table on database - it will merely reference an existing one.

## Events

### <a name="connect-event" href="#wiki-connect-event">@</a>connect

"connect" is emitted when the database connection is established.

### <a name="ready-event" href="#wiki-ready-event">@</a>ready

"ready" is emitted when metadata are loaded into memory.

### <a name="disconnect-event" href="#wiki-disconnect-event">@</a>disconnect

"disconnect" is emitted when the database is disconnected.