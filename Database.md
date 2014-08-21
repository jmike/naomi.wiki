Database represent an RDBMS

##### Methods

* constructor(options)
* connect([callback])
* disconnect([callback])
* query(sql, [params], [options], [callback])
* hasTable(tableName)
* getTableMeta(tableName)
* extend(tableName, customProperties)

##### Events

* connect
* ready
* disconnect