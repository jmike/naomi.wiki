# Database

A detailed description of the Database API.

## Table of Contents

* [Constructor](#constructor)
* [Methods](#methods)
  * [extend(spec)](#extend)

## Constructor

Creates a new Schema.

##### Parameters

* `spec` _(Object)_ a plain object where keys are the keys of the schema and values are their relative properties

##### Throws

_(Error)_ if spec is invalid.

##### Example

```javascript
var Schema = require('naomi/lib/Schema');

var schema = new Schema({
  id: {type: 'uuid'},
  firstname: {type: 'string', minLength: 3, maxLength: 45},
  lastname: {type: 'string', minLength: 3, maxLength: 45},
  age: {type: 'integer'}
});
```

## Methods

### <a name="extend" href="extend">#</a>extend(spec) -> Schema

Extends schema with the given spec object.

##### Parameters

* `spec` _(Object)_ where keys are the name 

##### Returns

Returns _this_ Schema to allow method chaining.

##### Example

```javascript
schema.extend({
  age: {type: 'integer', min: 18, max: 99}, // overwrite previously-defined age with min and max properties
  date_employed: date: {type: 'date', min: '2016-03-25', format: 'YYYY-MM-DD'},
});
```