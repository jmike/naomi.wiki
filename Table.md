> [Wiki](Home) ▸ [[API Reference]] ▸ **Table**

A detailed description of the Table class, part of the Naomi relational database client.

## Table of Contents

* [Methods](#wiki-methods)
  * [hasColumn(column)](#wiki-hasColumn)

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
columns | ...string | the name of the column(s)

###### Example

```javascript
if (table.isPrimaryKey('employee_id', 'company_id')) {
  console.log('Table has a compound primary key, consisting of employee_id + company_id');
}
```