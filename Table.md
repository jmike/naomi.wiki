> [Wiki](Home) ▸ [[API Reference]] ▸ **Table**

A detailed description of the Table class.

## Table of Contents

* [Quick start](#wiki-quick-start)
* [Methods](#wiki-methods)
  * [get(selector, [options], [callback])](#wiki-get)
  * [count(selector, [options], [callback])](#wiki-count)
  * [del(selector, [options], [callback])](#wiki-del)
  * [add(records, [callback])](#wiki-add)
  * [set(records, [callback])](#wiki-set)
  * [hasColumn(column)](#wiki-hasColumn)
  * [isPrimaryKey(*columns)](#wiki-isPrimaryKey)
  * [isUniqueKey(*columns)](#wiki-isUniqueKey)
  * [isIndexKey(*columns)](#wiki-isIndexKey)

## Quick start

Create a new Table using the [Database#extend()](https://github.com/jmike/naomi/wiki/Database#extend) method of an _existing_ database instance.

```javascript
var employees = db.extend('employees');
```

You may also add custom methods to the table, which is useful for structuring complex queries.

```javascript
var employees = db.extend('employees', {

  countEmployeesWithLastname: function (lastname) {
    var sql = 'SELECT COUNT(*) AS "count" FROM employees WHERE lastname = ?;',
      params = [lastname];

    return db.query(sql, params)
      .then(function (records) {
        return records[0].count;
      });
  }

});
```

## Methods

### <a name="get" href="#wiki-get">#</a>get(selector, [options], [callback]) -> promise

Retrieves the designated record(s) from table. Returns a promise resolving to an array of records.

##### Parameters

* `selector` _(boolean, number, string, Date, object, Array, null)_ selector to match records in table
* `options` _(object)_ optional query options
  * `order` _(string, object, Array)_ order expression to sort returned records
  * `limit` _(string, number)_ max number of records to return from table - must be a positive integer, i.e. limit > 0
  * `offset` _(string, number)_ number of records to skip from table - must be a non-negative integer, i.e. offset >= 0
* `callback` _(function)_ optional callback function

##### Example

```javascript
employees.get({
  age: 30
}, {
  order: {lastname: 'desc'},
  limit: 5,
  offset: 2
})
  .then(function (records) {
    if (records.length !== 0) {
      // do something with records
    }
  })
  .catch(function (err) {
    console.error(err);
  });
```

### <a name="count" href="#wiki-count">#</a>count(selector, [options], [callback]) -> promise

Counts the designated records in table. Returns a promise resolving to the count of records.

##### Parameters

* `selector` _(boolean, number, string, Date, object, Array, null)_ selector to match records in table
* `options` _(object)_ optional query options
  * `limit` _(string, number)_ max number of records to return from table - must be a positive integer, i.e. limit > 0
  * `offset` _(string, number)_ number of records to skip from table - must be a non-negative integer, i.e. offset >= 0
* `callback` _(function)_ optional callback function

##### Example

```javascript
employees.count({age: 30})
  .then(function (n) {
    console.log(n + ' employees found');
  })
  .catch(function (err) {
    console.error(err);
  });
```

### <a name="del" href="#wiki-del">#</a>del(selector, [options], [callback]) -> promise

Deletes the designated records from table. Returns a promise.

##### Parameters

* `selector` _(boolean, number, string, Date, object, Array, null)_ selector to match records in table
* `options` _(object)_ optional query options
  * `order` _(string, object, Array)_ order expression to sort records for deletion
  * `limit` _(string, number)_ max number of records to delete from table - must be a positive integer, i.e. limit > 0
* `callback` _(function)_ optional callback function

##### Example

```javascript
employees.del({id: 1})
  .then(function () {
    console.log('Employee #1 has been deleted');
  })
  .catch(function (err) {
    console.error(err);
  });
```

### <a name="add" href="#wiki-add">#</a>add(records, [callback]) -> promise

Creates the specified record(s) in table. Returns a promise with the primary key(s) of the created records.

##### Parameters

* `records` _(object, Array<object>)_ records to create in table
* `callback` _(function)_ optional callback function

##### Example

```javascript
employees.add({
  firstname: 'Donnie',
  lastname: 'Azoff',
  age: 36
})
  .then(function (pk) {
    // do something with primary key
  })
  .catch(function (err) {
    console.error(err);
  });
```

##### Notes

* This method is for inserting records to table, similar to the HTTP POST method.

### <a name="set" href="#wiki-set">#</a>set(records, [callback]) -> promise

Creates or updates (if already exists) the specified record(s) in table. Returns a promise with the primary key(s) of the created/updated records.

##### Parameters

* `records` _(object, Array<object>)_ records to create/update in table
* `callback` _(function)_ optional callback function

##### Example

```javascript
employees.set({
  id: 2,
  firstname: 'Donnie',
  lastname: 'Azoff',
  age: 37
})
  .then(function (pk) {
    // do something with primary key
  })
  .catch(function (err) {
    console.error(err);
  });
```

##### Notes

* This method is both for inserting and updating records in table, similar to the HTTP PUT method.
* You may update a record based on a primary key or a unique key.

### <a name="hasColumn" href="#wiki-hasColumn">#</a>hasColumn(column) -> boolean

Indicates whether the specified column exists in table.

##### Parameters

* `column` _(string)_ the name of the column

##### Example

```javascript
if (table.hasColumn('id')) {
  console.log('Column "id" exists in table');
}
```

##### Notes

* This method will always return false until database emits ready, which effectively means that metadata have been loaded in memory.

### <a name="isPrimaryKey" href="#wiki-isPrimaryKey">#</a>isPrimaryKey(*columns) -> boolean

Indicates whether the specified column(s) represent a primary key in table.

##### Parameters

* `columns` _(...string)_ the name(s) of the column(s)

##### Example

```javascript
if (table.isPrimaryKey('employee_id', 'company_id')) {
  console.log('Table has a compound primary key, consisting of employee_id + company_id');
}
```

##### Notes

* This method will always return false until database emits ready, which effectively means that metadata have been loaded in memory.
* Primary keys may be compound, i.e. composed of multiple columns, hence the acceptance of multiple params in this function.

### <a name="isUniqueKey" href="#wiki-isUniqueKey">#</a>isUniqueKey(*columns) -> boolean

Indicates whether the specified column(s) represent a unique key in table.

##### Parameters

* `columns` _(...string)_ the name(s) of the column(s)

##### Example

```javascript
if (table.isUniqueKey('uuid')) {
  console.log('Column "uuid" is unique key in table');
}
```

##### Notes

* This method will always return false until database emits ready, which effectively means that metadata have been loaded in memory.
* Unique keys may be compound, i.e. composed of multiple columns, hence the acceptance of multiple params.

### <a name="isIndexKey" href="#wiki-isIndexKey">#</a>isIndexKey(*columns) -> boolean

Indicates whether the specified column(s) represent a index key in table.

##### Parameters

* `columns` _(...string)_ the name(s) of the column(s)

##### Example

```javascript
if (table.isIndexKey('firstname', 'lastname')) {
  console.log('You may user firstname + lastname to retrieve records efficiently');
}
```

##### Notes

* This method will always return false until database emits ready, which effectively means that metadata have been loaded in memory.
* Index keys may be compound, i.e. composed of multiple columns, hence the acceptance of multiple params.