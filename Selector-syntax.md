> [Wiki](Home) ▸ [[API Reference]] ▸ **Selector syntax**

Selectors are used to match records in database. 

They were never meant to replace the expressiveness of a _WHERE clause_. They do however try to provide a simple, quick, self-explanatory way of matching records.

## Table of Contents

* [Quick start](#wiki-quick-start)
* [Plain value selectors](#wiki-plain-value-selectors)
* [Composite selectors](#wiki-composite-selectors)
* [Multiple selectors](#wiki-multiple-selectors)
* [Using operators](#wiki-using-operators)
* [Allowed operators](#wiki-operators)

## Quick start

Selectors are used in [Table#get()](Table#get), [Table#count()](Table#count) and [Table#del()](Table#del) methods.

```javascript
employees.get({age: 30})
  .then(function (records) {
    // do something with records
  })
  .catch(function (err) {
    console.error(err);
  });
```

## Allowed operators

* `=` - equal operator
* `!=` not equal operator
* `>` greater than operator
* `>=` greater than or equal operator
* `<` less than operator
* `<=` less than or equal operator