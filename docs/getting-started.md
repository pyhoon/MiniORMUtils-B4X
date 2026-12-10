# Getting started

## Requirements

Install the MiniORMUtils B4X library and the database library appropriate for your target:

| Target | Database support | B4X dependencies |
| --- | --- | --- |
| B4A | SQLite | SQL, SQLCipher (optional for encrypted SQLite) |
| B4i | SQLite | iSQL |
| B4J | SQLite, MariaDB, MySQL | jSQL, jServer, JavaObject |

The dependencies listed in the project manifest may include libraries used by the sample project as well.

## Initialize

```b4x
Dim DB As MiniORM
DB.Initialize
```

SQLite is the default database type. Configure the database filename if needed:

```b4x
DB.Settings.DBFile = "app.db"
```

## Configure MySQL or MariaDB (B4J)

```b4x
DB.Initialize
Dim MS As MiniORMSettings
MS.Initialize
MS.DBType = DB.MYSQL ' Use DB.MARIADB for MariaDB.
MS.JdbcUrl = "jdbc:mysql://{DbHost}:{DbPort}/{DbName}?characterEncoding=utf8&useSSL=False"
MS.Driver = "com.mysql.cj.jdbc.Driver"
MS.DBName = "app"
MS.DbHost = "localhost"
MS.User = "root"
MS.Password = "password"
DB.Settings = MS
```

Use credentials appropriate to your environment. Avoid committing real passwords to source control.

## Create and connect to a database

For SQLite, `CreateSQLite` creates the database file. For MariaDB/MySQL use the asynchronous database operation:

```b4x
#If MySQL Or MariaDB
Wait For (DB.CreateDatabaseAsync) Complete (Success As Boolean)
#Else
Dim Success As Boolean = DB.CreateSQLite
#End If

If Success Then DB.Open
```

See the [usage guide](usage.md) for schema and query examples.
