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
  * host {string} hostname of the database server.
  * port {(string|number)} port number of the database server.
  * user {string} user to access the database.
  * password {string} the password of the user.
  * database {string} the name of the database.
  * poolSize {number} number of unique connections to maintain in the pool - default: 10.
  * poolIdleTimeout {number} max milliseconds a connection can go unused before it is removed from the pool and destroyed - default: 30000.
  * reapIntervalMillis {number} frequency to check for idle clients within the client pool - default: 1000.

###### Example

```javascript
var db = naomi.create('postgres', {
  host: 'localhost',
  port: 5432,
  user: 'user',
  password: 'password',
  database: 'testdb'
});
```

###### Note

Naomi automatically reads and assigns the following environmental variables to connection properties, depending on the database type.

Property | MySQL | Postgres
:--- | :--- | :---
host | MYSQL_HOST | POSTGRES_HOST
port | MYSQL_PORT | POSTGRES_PORT
user | MYSQL_USER | POSTGRES_USER
password | MYSQL_PASSWORD | POSTGRES_PASSWORD
database | MYSQL_DATABASE | POSTGRES_DATABASE