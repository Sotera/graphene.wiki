### Case Sensitivity in MSSQL

This can be an issue which causes non deterministic results between the same sets of data on separate database instances.

http://stackoverflow.com/questions/1411161/sql-server-check-case-sensitivity

Collation can be set at various levels:

* Server
* Database
* Column

Note: you could have a Case Sensitive Column in a Case Insensitive database. A situation where a business case could be made for case senstivity of a single column of data is not likely, but it is possible.

##### Check Server Collation
```SQL
SELECT SERVERPROPERTY('COLLATION')
```

##### Check Database Collation
```SQL
SELECT DATABASEPROPERTYEX('AdventureWorks', 'Collation') SQLCollation;
```

##### Check Column Collation
```SQL
select table_name, column_name, collation_name
from information_schema.columns
where table_name = @table_name
```

Sometimes the database must be rebuilt during an upgrade, and this may change case sensitivity settings.
