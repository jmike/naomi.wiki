# Schema

A detailed description of the Schema API.

## Table of Contents

* [Constructor](#constructor)
* [Methods](#methods)
  * [extend(spec)](#extend)
  * [index(payload, options)](#index)
  * [hasKey(key)](#hasKey)

## Constructor

Creates a new Schema.

##### Parameters

* `spec` _(Object)_ a plain object where keys are the keys of the schema and values are their relative datatype properties

##### Throws

_(TypeError)_ if spec is invalid.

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

##### Throws

_(TypeError)_ if spec is invalid.

##### Example

```javascript
schema.extend({
  age: {type: 'integer', min: 18, max: 99}, // overwrite previously-defined age with min and max properties
  date_employed: date: {type: 'date', min: '2016-03-25', format: 'YYYY-MM-DD'},
});
```

### <a name="index" href="index">#</a>index(payload, options) -> Schema

Creates the specified index in schema.

##### Parameters

* `payload` _(Object)_ a plain object where keys are keys already defined in this schema and values represent the type of the index, i.e. 1 for ASC, -1 for DESC
* `options` _(Object)_ index options (optional)
  * `name` _(string)_ the name of the index in schema (optional)
  * `type` _(string)_ the type of the index, i.e. "primary", "unique" or "index" (optional; defaults to "index")

##### Returns

Returns _this_ Schema to allow method chaining.

##### Throws

_(TypeError)_ if payload or options are invalid.

##### Example

```javascript
schema.index({
  age: -1
}, {
  name: 'idx_age',
  type: 'index'
});
```

### <a name="hasKey" href="hasKey">#</a>hasKey(key) -> boolean

Indicates whether the specified key exists in schema.

##### Parameters

* `key` _(string)_ the name of the key

##### Returns

Returns true if key exists, false if not.

##### Example

```javascript
if (schema.hasKey('firstname')) {
  console.log('firstname exists in schema');
}
```