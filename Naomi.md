## Table of Contents

* [Intro](#intro)
* [Methods](#methods)
  * [create(engineId, [connectionProperties])](#create)

## Intro

Naomi is a singleton. It is the first entry point of the homonymous module.

You may load naomi by calling ...

```javascript
var naomi = require('naomi');
```

... or using the es2015 import statement ...

```javascript
import naomi from 'naomi';
```

Naomi is fully expandable. It allows creating and registering _database engines_ to handle different database types.

```javascript
var naomi = require('naomi');
var mysql = require('naomi-mysql');

naomi.register(mysql);
```

## Methods

### <a name="create" href="create">#</a>[create(engineId, [connectionProperties])] -> [[Database]]

Creates and returns a new [[Database]] instance of the designated engine.

##### Arguments

1. `engineId` _(string)_ database engine identifier, e.g. "mysql", "postgres".
2. `connectionProperties` _(Object)_ connection properties (optional).

##### Returns

Returns a new [[Database]] instance.

##### Example

```javascript
var naomi = require('naomi');
require('naomi-mysql'); // load mysql engine

var db = naomi.create('mysql', {
  host: process.env.MYSQL_HOST,
  port: parseInt(process.env.MYSQL_PORT, 10),
  user: process.env.MYSQL_USER,
  password: process.env.MYSQL_PASSWORD,
  database: process.env.MYSQL_DATABASE
});
```