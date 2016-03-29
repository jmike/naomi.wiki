A detailed description of the Database API.

## Table of Contents

* [Constructor](#constructor)
* [Methods](#methods)
  * [connect([callback])](#connect)
  * [disconnect([callback])](#disconnect)
  * [collection(name, [schema])](#collection)

## Constructor

Creates a new Database.

##### Arguments

1. `connectionProperties` _(Object)_ connection properties.

##### Example

```javascript
var naomi = require('naomi');

var db = naomi.create({
  // connection properties go here
});
```

## Methods

### <a name="connect" href="connect">#</a>connect([callback]) -> Promise

Connects to database using the connection properties specified at construction time.

##### Arguments

1. `callback` _(Function<Error>)_ callback function (optional).

##### Returns

Returns a [bluebird](http://bluebirdjs.com/docs/api-reference.html) promise.

##### Example

```javascript
db.connect()
  .then(() => {
    console.log('Connected to db');
  })
  .catch((err) => {
    console.error(err);
  });
```

### <a name="disconnect" href="disconnect">#</a>disconnect([callback]) -> Promise

Disconnects from database.

##### Arguments

1. `callback` _(Function<Error>)_ callback function (optional).

##### Returns

Returns a [bluebird](http://bluebirdjs.com/docs/api-reference.html) promise.

##### Example

```javascript
db.disconnect()
  .then(() => {
    console.log('Disconnected from db');
  })
  .catch((err) => {
    console.error(err);
  });
```

##### Note

Database instance will become practically useless after calling this method.

### <a name="collection" href="collection">#</a>collection(name, [schema]) -> [[Collection]]

Constructs and returns a new Collection with the specified schema.

##### Arguments

1. `name` _(string)_ the name of the collection.
2. `schema` _(Object, [[Schema]])_ the collection schema (optional).

##### Returns

Returns a new [[Collection]] instance.

##### Example

```javascript
var employees = db.collection('employees', {
  id: {type: 'integer', autoinc: true},
  firstname: {type: 'string', maxLength: 45},
  lastname: {type: 'string', maxLength: 45},
  email: {type: 'email', trim: true},
  age: {type: 'string', min: 18, max: 100},
});
```
