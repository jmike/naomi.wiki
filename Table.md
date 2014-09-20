> [Wiki](Home) ▸ [[API Reference]] ▸ **Table**

A detailed description of the Table class, part of the Naomi relational database client.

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

Create a new Table using the [Database#extend()](https://github.com/jmike/naomi/wiki/Database#extend) method of an **existing** database instance.

```javascript
var db = naomi.create('mysql', {
  host: 'localhost',
  port: 3306,
  user: 'user',
  password: 'password',
  database: 'schema'
});
```

You may also add custom methods to the table, which is useful for complex queries.

```javascript
var employees = db.extend('employees', {

  countEmployeesWithLastname: function (lastname) {
    var sql = 'SELECT COUNT(*) AS "count" FROM employees WHERE lastname = ?;',
      params = [lastname];

    return db.query(sql, params).then(function (records) {
      return records[0].count;
    });
  }

});
```

## Methods

### <a name="get" href="#wiki-get">#</a>get(selector, [options], [callback]) -> promise

Retrieves the designated record(s) from table. Returns a promise resolving to an array of records.

##### Parameters

Name | Type | Description | Notes
:--- | :--- | :--- | :---
selector | boolean, number, string, Date, object, Array, null | selector to match records in table | required
options | object | query options | optional
callback | function | a callback function | optional

###### Available query options

Name | Type | Description
:--- | :--- | :---
order | string, object, Array | an order expression to sort returned records
limit | string, number | max number of records to return from table - must be a positive integer, i.e. limit > 0
offset | string, number | number of records to skip from table - must be a non-negative integer, i.e. offset >= 0

##### Example

```javascript
employees.get({age: 30}, {
  order: {lastname: 'desc'},
  limit: 5,
  offset: 2
}).then(function (records) {
  if (records.length !== 0) {
    // do something with records
  }
}).catch(function (err) {
  console.error(err);
});
```

### <a name="count" href="#wiki-count">#</a>count(selector, [options], [callback]) -> promise

Counts the designated records in table. Returns a promise resolving to the count of records.

##### Parameters

Name | Type | Description | Notes
:--- | :--- | :--- | :---
selector | boolean, number, string, Date, object, Array, null | selector to match records in table | required
options | object | query options | optional
callback | function | a callback function | optional

###### Available query options

Name | Type | Description
:--- | :--- | :---
limit | string, number | max number of records to return from table - must be a positive integer, i.e. limit > 0
offset | string, number | number of records to skip from table - must be a non-negative integer, i.e. offset >= 0

##### Example

```javascript
employees.count({age: 30}).then(function (n) {
  console.log(n + ' employees found');
}).catch(function (err) {
  console.error(err);
});
```

### <a name="del" href="#wiki-del">#</a>del(selector, [options], [callback]) -> promise

Deletes the designated records from table. Returns a promise.

##### Parameters

Name | Type | Description | Notes
:--- | :--- | :--- | :---
selector | boolean, number, string, Date, object, Array, null | selector to match records in table | required
options | object | query options | optional
callback | function | a callback function | optional

###### Available query options

Name | Type | Description
:--- | :--- | :---
order | string, object, Array | an order expression to sort returned records
limit | string, number | max number of records to return from table - must be a positive integer, i.e. limit > 0

##### Example

```javascript
employees.del({id: 1}).then(function () {
  console.log('Employee with id 1 has been deleted');
}).catch(function (err) {
  console.error(err);
});
```

### <a name="add" href="#wiki-add">#</a>add(records, [callback]) -> promise

Creates the specified record(s) in table. Returns a promise with the primary key(s) of the created records.

##### Parameters

Name | Type | Description| Notes
:--- | :--- | :--- | :---
records | object, Array | the records to create | required
callback | function | a callback function | optional

##### Example

```javascript
employees.add({
  firstname: 'Donnie',
  lastname: 'Azoff',
  age: 36
}).then(function (pk) {
  // do something with primary key
}).catch(function (err) {
  console.error(err);
});
```

##### Notes

* This method is for inserting records to table, similar to the HTTP POST method.

### <a name="set" href="#wiki-set">#</a>set(records, [callback]) -> promise

Creates or updates (if already exists) the specified record(s) in table. Returns a promise with the primary key(s) of the created/updated records.

##### Parameters

Name | Type | Description | Notes
:--- | :--- | :--- | :---
records | object, Array | the records to create/update | required
callback | function | a callback function | optional

##### Example

```javascript
employees.set({
  id: 2,
  firstname: 'Donnie',
  lastname: 'Azoff',
  age: 37
}).then(function (pk) {
  // do something with primary key
}).catch(function (err) {
  console.error(err);
});
```

##### Notes

* This method is both for inserting and updating records in table, similar to the HTTP PUT method.
* You may update a record based on a primary key or a unique key.

### <a name="hasColumn" href="#wiki-hasColumn">#</a>hasColumn(column) -> boolean

Indicates whether the specified column exists in table.

##### Parameters

Name | Type | Description | Notes
:--- | :--- | :--- | :---
column | string | the name of the column | required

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

Name | Type | Description | Notes
:--- | :--- | :--- | :---
columns | ...string | the name(s) of column(s) | required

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

Name | Type | Description | Notes
:--- | :--- | :--- | :---
columns | ...string | the name(s) of column(s) | required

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

Name | Type | Description | Notes
:--- | :--- | :--- | :---
columns | ...string | the name(s) of column(s) | required

##### Example

```javascript
if (table.isIndexKey('firstname', 'lastname')) {
  console.log('You may user firstname + lastname to retrieve records efficiently');
}
```

##### Notes

* This method will always return false until database emits ready, which effectively means that metadata have been loaded in memory.
* Index keys may be compound, i.e. composed of multiple columns, hence the acceptance of multiple params.