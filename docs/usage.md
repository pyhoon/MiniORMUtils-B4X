# Usage guide

The examples below assume `DB` has been initialized and configured. For MariaDB/MySQL, use the matching async methods where noted.

## Check and create a database

SQLite exposes synchronous methods; MariaDB/MySQL use the async variants:

```b4x
#If MySQL Or MariaDB
Wait For (DB.ExistAsync) Complete (DbFound As Boolean)
#Else
Dim DbFound As Boolean = DB.Exist
#End If

If DbFound = False Then
	#If MySQL Or MariaDB
	Wait For (DB.CreateDatabaseAsync) Complete (Success As Boolean)
	#Else
	Dim Success As Boolean = DB.CreateSQLite
	#End If
End If

DB.Open
```

## Create a table

Create a table with default column definitions:

```b4x
DB.Table = "categories"
DB.Columns = Array("category_code", "category_name")
DB.Create
```

Or provide column types, lengths, defaults, and a foreign key:

```b4x
DB.Table = "products"
DB.Columns.Add(CreateMap("N": "category_id", "T": DB.INTEGER))
DB.Columns.Add(CreateMap("N": "product_code", "S": 12))
DB.Columns.Add(CreateMap("N": "product_name"))
DB.Columns.Add(CreateMap("N": "product_price", "T": DB.DECIMAL, "S": "10,2", "D": 0.0))
DB.Columns.Add(CreateMap("N": "product_image", "T": DB.BLOB))
DB.Foreign = "category_id"
DB.References("categories", "id")
DB.Create
```

## Insert rows

Supply values in the same order as the columns. Parameterized values avoid building SQL values directly into a query.

```b4x
DB.Columns = Array("category_id", "product_code", "product_name", "product_price")
DB.InsertWithParams = Array(2, "T001", "Teddy Bear", 99.9)
DB.InsertWithParams = Array(1, "H001", "Hammer", 15.75)
Wait For (DB.ExecuteBatchAsync) Complete (Success As Boolean)
DB.Close
```

## Select and read rows

```b4x
DB.Open
DB.Table = "categories"
DB.Query
Dim Data As List = DB.Results
Dim Rows As Int = DB.RowCount
DB.Close
```

Retrieve a row by ID:

```b4x
DB.Open
DB.Find(3)
If DB.Found Then Log(DB.First)
DB.Close
```

## Filter, sort, and join

Use conditions and parameters together so input values are bound as query parameters:

```b4x
DB.Table = "products"
DB.Conditions = Array("category_id = ?", "product_price > ?")
DB.Parameters = Array(2, 50)
DB.OrderBy = CreateMap("id": "DESC")
```

Join another table and add a parameterized predicate:

```b4x
DB.Table = "products p"
DB.Columns = Array("p.*", "c.category_name")
DB.Join("LEFT", "categories c", Array("p.category_id = c.id"))
DB.WhereParam("c.id = ?", CategoryId)
```

## Update and delete

```b4x
' Update
DB.Table = "products"
DB.Columns = Array("category_id", "product_code", "product_name", "product_price")
DB.Id = 2
DB.SaveWithParams = Array(Category_Id, Product_Code, Product_Name, Product_Price)

' Soft delete (where supported/configured)
DB.Id = 3
DB.SoftDelete

' Permanent delete
DB.Id = 4
DB.Delete

' Delete multiple rows
DB.Destroy(Array(2, 3))
```

## SQLCipher

For encrypted SQLite, set a password before creating or opening the database. B4A requires the SQLCipher library; B4J requires a sqlite-jdbc build with SQLCipher support.

```b4x
DB.Initialize
DB.Settings.DBFile = "app.db"
DB.SQLitePassword = "mySecretPassword"
DB.CreateSQLite
DB.Open
```

## Batch queries

Add queries to the batch instead of executing each one immediately, then run the batch:

```b4x
DB.QueryAddToBatch = True
```

## Inspect generated SQL

Disable query execution to inspect a generated statement:

```b4x
DB.Initialize
DB.DbType = DB.SQLITE
DB.QueryExecute = False
DB.Table = "categories"
Log(DB.Statement)
```

Set `DB.ShowExtraLogs = True` to enable additional query logs.
