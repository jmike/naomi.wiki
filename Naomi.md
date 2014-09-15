> [Wiki](Home) ▸ [[API Reference]] ▸ **naomi**

A detailed description of the naomi module.

## Table of Contents

* [Methods](#wiki-methods)
  * [create(type, properties)](#wiki-create)

## Methods

#### <a name="create" href="#wiki-create">#</a>create(type, properties) -> [Database](https://github.com/jmike/naomi/wiki/Database)

Creates and returns a new Database of the designated type.

###### Parameters

1. type - {string} the Database type, i.e. "mysql", "postgres"..
2. properties - {object} **optional** connection properties.
  * host {string} **optional** hostname of the database.
  * port {(string|number)} **optional** port number of the database.
  * user {string} **optional** user to access the database.
  * password {string} **optional** the password of the user.
  * database {string} **optional** the name of the database.
  * poolSize {number} **optional** number of unique connections to maintain in the pool - default: 10.
  * poolIdleTimeout {number} **optional** max milliseconds a connection can go unused before it is removed from the pool and destroyed - default: 30000.
  * reapIntervalMillis {number} **optional** frequency to check for idle clients within the client pool - default: 1000.

###### Example

```javascript
var db = naomi.create('postgres', {
  host: 'localhost',
  port: 5432,
  user: 'user',
  password: 'password',
  database: 'testdb'
});