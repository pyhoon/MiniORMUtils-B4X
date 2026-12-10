# Reference

## Supported databases

| Database | B4A | B4i | B4J |
| --- | --- | --- | --- |
| SQLite | Yes | Yes | Yes |
| MariaDB | No | No | Yes |
| MySQL | No | No | Yes |

## Common members

| Member | Purpose |
| --- | --- |
| `Initialize` | Initialize a MiniORM instance. |
| `Settings` | Configure database type and connection settings. |
| `Table` | Set the table or table expression for an operation. |
| `Columns` | Set columns for schema creation or queries. |
| `Create` | Create a table from the configured schema. |
| `Query` | Execute a select operation. |
| `Find(id)` | Find a row by its ID. |
| `Results`, `First`, `RowCount` | Read query results. |
| `InsertWithParams` | Add an insert using bound values. |
| `SaveWithParams` | Save/update a row using bound values. |
| `Delete`, `SoftDelete`, `Destroy` | Delete one or more rows. |
| `Open`, `Close` | Open and close a database connection. |
| `Exist`, `CreateSQLite` | Check or create a SQLite database. |
| `ExistAsync`, `CreateDatabaseAsync` | Async database operations, primarily for MariaDB/MySQL. |

## MiniORMSettings

Settings include database type, SQLite filename/password, JDBC URL, driver, database name, host, username, and password. Initialize a `MiniORMSettings` value before assigning it to `DB.Settings`.

The full declarations and latest API are in [`source/MiniORM.bas`](https://github.com/pyhoon/MiniORMUtils-B4X/blob/main/source/MiniORM.bas).
