> [Wiki](Home) ▸ [[API Reference]] ▸ **Table**

A detailed description of the Table class, part of the Naomi relational database client.

## Table of Contents

* [Methods](#wiki-methods)
  * [hasColumn(column)](#wiki-hasColumn)
  * [isPrimaryKey(*columns)](#wiki-isPrimaryKey)
  * [isUniqueKey(*columns)](#wiki-isUniqueKey)
  * [isIndexKey(*columns)](#wiki-isIndexKey)

## Methods

#### <a name="hasColumn" href="#wiki-hasColumn">#</a>hasColumn(column) -> boolean

Indicates whether the specified column exists in table.

###### Parameters

Name | Type | Description
:--- | :--- | :---
column | string | the name of the column

###### Example

```javascript
if (table.hasColumn('id')) {
  console.log('Column "id" exists in table');
}
```

###### Notes

* This method will always return false until the table's database is ready.

#### <a name="isPrimaryKey" href="#wiki-isPrimaryKey">#</a>isPrimaryKey(*columns) -> boolean

Indicates whether the specified column(s) represent a primary key in table.

###### Parameters

Name | Type | Description
:--- | :--- | :---
columns | ...string | the name(s) of column(s)

###### Example

```javascript
if (table.isPrimaryKey('employee_id', 'company_id')) {
  console.log('Table has a compound primary key, consisting of employee_id + company_id');
}
```

###### Notes

* This method will always return false until the table's database is ready.
* Primary keys may be compound, i.e. composed of multiple columns, hence the acceptance of multiple params in this function.

#### <a name="isUniqueKey" href="#wiki-isUniqueKey">#</a>isUniqueKey(*columns) -> boolean

Indicates whether the specified column(s) represent a unique key in table.

###### Parameters

Name | Type | Description
:--- | :--- | :---
columns | ...string | the name(s) of column(s)

###### Example

```javascript
if (table.isUniqueKey('uuid')) {
  console.log('Column "uuid" is unique key in table');
}
```

###### Notes

* This method will always return false until the table's database is ready.
* Unique keys may be compound, i.e. composed of multiple columns, hence the acceptance of multiple params.

#### <a name="isIndexKey" href="#wiki-isIndexKey">#</a>isIndexKey(*columns) -> boolean

Indicates whether the specified column(s) represent a index key in table.

###### Parameters

Name | Type | Description
:--- | :--- | :---
columns | ...string | the name(s) of column(s)

###### Example

```javascript
if (table.isIndexKey('firstname', 'lastname')) {
  console.log('You may user firstname + lastname to retrieve records efficiently');
}
```

###### Notes

* This method will always return false until the table's database is ready.
* Index keys may be compound, i.e. composed of multiple columns, hence the acceptance of multiple params.