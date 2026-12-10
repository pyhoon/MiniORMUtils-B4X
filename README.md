# MiniORMUtils-B4X
Version: 6.10

[![B4X](https://img.shields.io/badge/B4X-B4A%20%7C%20B4i%20%7C%20B4J-2563EB?style=flat-square)](https://www.b4x.com/)
[![SQLite](https://img.shields.io/badge/SQLite-B4A%20%7C%20B4i%20%7C%20B4J-22B8EA?style=flat-square)](https://pyhoon.github.io/MiniORMUtils-B4X/#/getting-started)
[![MySQL](https://img.shields.io/badge/MySQL%20%2F%20MariaDB-B4J-F5B700?style=flat-square)](https://pyhoon.github.io/MiniORMUtils-B4X/#/getting-started)
[![License](https://img.shields.io/badge/license-MIT-2EA44F?style=flat-square)](LICENSE)
[![Version](https://img.shields.io/badge/version-6.10-blue?style=flat-square)](manifest.txt)
[![Docs](https://img.shields.io/badge/docs-online-0E8FC0?style=flat-square)](https://pyhoon.github.io/MiniORMUtils-B4X/)

📚 **[Full documentation](https://pyhoon.github.io/MiniORMUtils-B4X/)** · [Getting started](https://pyhoon.github.io/MiniORMUtils-B4X/#/getting-started) · [Usage guide](https://pyhoon.github.io/MiniORMUtils-B4X/#/usage) · [Reference](https://pyhoon.github.io/MiniORMUtils-B4X/#/reference)

<img src="miniorm.png" width="360" alt="MiniORM logo" />

MiniORMUtils is a lightweight object-relational mapper (ORM) for creating database schemas and running SQL queries in B4X. It is suitable for Web API projects and other database-backed apps.

- **SQLite** on B4A, B4i, and B4J
- **MariaDB** and **MySQL** on B4J
- Parameterized CRUD, filters, joins, and batch operations
- Optional **SQLCipher** encryption for SQLite

## Installation

Copy `release/MiniORMUtils.b4xlib` to your B4X additional libraries folder. See the [getting started guide](https://pyhoon.github.io/MiniORMUtils-B4X/#/getting-started) for target-specific dependencies.

## Quick start

### Initialize and create a SQLite database

```b4x
Dim DB As MiniORM
DB.Initialize
DB.Settings.DBFile = "app.db"
DB.CreateSQLite
DB.Open
```

For MariaDB/MySQL, configure `MiniORMSettings` instead and use `ExistAsync` / `CreateDatabaseAsync`. See [Configure MySQL or MariaDB](https://pyhoon.github.io/MiniORMUtils-B4X/#/getting-started?id=configure-mysql-or-mariadb-b4j).

### Create a table

```b4x
DB.Table = "products"
DB.Columns.Add(CreateMap("N": "category_id", "T": DB.INTEGER))
DB.Columns.Add(CreateMap("N": "product_code", "S": 12))
DB.Columns.Add(CreateMap("N": "product_name"))
DB.Columns.Add(CreateMap("N": "product_price", "T": DB.DECIMAL, "S": "10,2", "D": 0.0))
DB.Foreign = "category_id"
DB.References("categories", "id")
DB.Create
```

For a table with text-only columns, assign the column names directly:

```b4x
DB.Table = "categories"
DB.Columns = Array("category_code", "category_name")
DB.Create
```

### Insert rows

```b4x
DB.Columns = Array("category_id", "product_code", "product_name", "product_price")
DB.InsertWithParams = Array(2, "T001", "Teddy Bear", 99.9)
DB.InsertWithParams = Array(1, "H001", "Hammer", 15.75)
Wait For (DB.ExecuteBatchAsync) Complete (Success As Boolean)
```

### Query rows

```b4x
DB.Table = "products"
DB.Conditions = Array("product_price > ?")
DB.Parameters = Array(50)
DB.OrderBy = CreateMap("id": "DESC")
DB.Query
Dim Rows As List = DB.Results
```

Find a row by ID:

```b4x
DB.Find(2)
If DB.Found Then Log(DB.First)
```

### Update and delete

```b4x
DB.Table = "products"
DB.Columns = Array("category_id", "product_code", "product_name", "product_price")
DB.Id = 2
DB.SaveWithParams = Array(2, "T001", "Teddy Bear", 109.9)

DB.Id = 3
DB.SoftDelete ' Soft delete

DB.Id = 4
DB.Delete ' Permanent delete

DB.Destroy(Array(2, 3)) ' Delete multiple rows
```

### Filter, sort, and join

```b4x
DB.Table = "products p"
DB.Columns = Array("p.*", "c.category_name")
DB.Join("LEFT", "categories c", Array("p.category_id = c.id"))
DB.WhereParam("c.id = ?", CategoryId)
```

### Encrypted SQLite (SQLCipher)

Set the password before creating or opening the database:

```b4x
DB.Settings.DBFile = "app.db"
DB.SQLitePassword = "mySecretPassword"
DB.CreateSQLite
DB.Open
```

B4A requires the SQLCipher library; B4J requires a sqlite-jdbc build with SQLCipher support.

## Documentation

- [Getting started](https://pyhoon.github.io/MiniORMUtils-B4X/#/getting-started) — dependencies, configuration, and database setup.
- [Usage guide](https://pyhoon.github.io/MiniORMUtils-B4X/#/usage) — schema, CRUD, filtering, joins, and SQLCipher examples.
- [Reference](https://pyhoon.github.io/MiniORMUtils-B4X/#/reference) — supported databases and common members.
- [Source repository](https://github.com/pyhoon/MiniORMUtils-B4X) — issues and releases.

## Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue or pull request.

## Support

- Read the [documentation](https://pyhoon.github.io/MiniORMUtils-B4X/).
- Ask questions in the [B4X forum thread](https://www.b4x.com/android/forum/threads/b4x-sql-miniormutils.166030/).
- Report bugs in [GitHub Issues](https://github.com/pyhoon/MiniORMUtils-B4X/issues).
- Star the repository if you find it useful.

## Sponsor

If MiniORMUtils saves you time, you can support ongoing development:

[![PayPal](https://img.shields.io/badge/PayPal-donate-00457C?style=flat-square&logo=paypal&logoColor=white)](https://www.paypal.com/paypalme/aeric80)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-support-FF5E5B?style=flat-square&logo=kofi&logoColor=white)](https://ko-fi.com/aeric80)

## License

MIT — see [LICENSE](LICENSE).
