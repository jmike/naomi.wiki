> [Wiki](Home) ▸ [[API Reference]] ▸ **Transaction**

A detailed description of the Transaction class, part of Naomi relational db client.

## Table of Contents

* [Quick start](#wiki-quick-start)
* [Methods](#wiki-methods)
  * [query(sql, [params], [options], [callback])](#wiki-query)
  * [commit([callback])](#wiki-commit)

## Quick start

Create a new Transaction using the [Database#beginTransaction()](Database#beginTransaction) method of an _existing_ database instance.

```javascript
db.beginTransaction()
  .then(function (transaction) {
    // do something with transaction
  })
  .catch(function (err) {
    console.error(err);
  });
```

## Methods

### <a name="query" href="#wiki-query">#</a>query(sql, [params], [options], [callback]) -> promise

Runs the given SQL statement as part of the transaction.

##### Parameters

* `sql` _(string)_ a parameterised SQL statement
* `params` _(Array<*>)_ optional array of parameter values
* `options` _(object)_ optional query options
* `callback` _(function)_ optional callback function

##### Example

```javascript
db.beginTransaction()
  .then(function (transaction) {
    var sql = 'UPDATE `employees` SET `age` = `age` + 1 WHERE id = ?',
      params = [1];

    transaction.query(sql, params);
  })
  .catch(function (err) {
    console.error(err);
  });
```

### <a name="commit" href="#wiki-commit">#</a>commit([callback]) -> promise

Commits the transaction.

##### Parameters

* `sql` _(string)_ a parameterised SQL statement
* `params` _(Array<*>)_ optional array of parameter values
* `options` _(object)_ optional query options
* `callback` _(function)_ optional callback function

##### Example

```javascript
db.beginTransaction()
  .then(function (transaction) {
    var sql = 'UPDATE `employees` SET `age` = `age` + 1 WHERE id = ?',
      params = [1];

    transaction.query(sql, params)
      .then(function () {
        transaction.commit();
      });
  })
  .catch(function (err) {
    console.error(err);
  });
```

##### Notes

* The transaction instance will become effectively useless after calling this method.