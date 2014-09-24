> [Wiki](Home) ▸ [[API Reference]] ▸ **Selector syntax**

Selectors are used to match records in database. They were never meant to replace the expressiveness of a _WHERE clause_. They do however try to provide a simple, quick, self-explanatory way of matching records.

## Table of Contents

* [Quick start](#wiki-quick-start)
* [Plain value selectors](#wiki-plain-value-selectors)
* [Composite selectors](#wiki-composite-selectors)
* [Multiple selectors](#wiki-multiple-selectors)
* [Using operators](#wiki-using-operators)
* [Allowed operators](#wiki-operators)

## Quick start

Selectors are used in [Table#get()](Table#get), [Table#count()](Table#count) and [Table#del()](Table#del) methods. The most common form of a selector is `{column: value}`.

##### Example

```javascript
employees.get({age: 30})
  .then(function (records) {
    // do something with records
  })
  .catch(function (err) {
    console.error(err);
  });
```

This will result to the following SQL, run under the hood:

```sql
SELECT * FROM `employees` WHERE `age` = 30;
```

## Plain value selectors

Tables with simple primary keys (i.e. primary keys composed by a single column) may accept plain value selectors. Naomi will automatically identify the column name of the primary key.

##### Example

```javascript
employees.get(1)
  .then(function (records) {
    // do something with records
  })
  .catch(function (err) {
    console.error(err);
  });
```

This will result to the following SQL, run under the hood:

```sql
SELECT * FROM `employees` WHERE `id` = 1;
```

## Composite selectors

Composite selector can be used to match records based on multiple columns.

##### Example

```javascript
employees.get({
  first_name: 'Thomas',
  last_name: 'Anderson'
})
  .then(function (records) {
    // do something with records
  })
  .catch(function (err) {
    console.error(err);
  });
```

This will result to the following SQL, run under the hood:

```sql
SELECT * FROM `employees` WHERE `first_name` = 'Thomas' AND `last_name` ='Anderson';
```

## Multiple selectors

Multiple selectors can be used to match X or Y records in table.

```javascript
employees.get([1, {
  first_name: 'Thomas',
  last_name: 'Anderson'
}])
  .then(function (records) {
    // do something with records
  })
  .catch(function (err) {
    console.error(err);
  });
```

This will result to the following SQL, run under the hood:

```sql
SELECT * FROM `employees` WHERE `id` = 1 OR `first_name` = 'Thomas' AND `last_name` ='Anderson';
```

## Using operators

Operators can be used when equality is not enough.

```javascript
employees.get({age: {'>': 40}})
  .then(function (records) {
    // do something with records
  })
  .catch(function (err) {
    console.error(err);
  });
```

This will result to the following SQL, run under the hood:

```sql
SELECT * FROM `employees` WHERE `age` > 40;
```

## Allowed operators

* `=` - equal operator
* `!=` not equal operator
* `>` greater than operator
* `>=` greater than or equal operator
* `<` less than operator
* `<=` less than or equal operator