import sqlite3

Connect to a database, create a cursor then close the connection

```python
conn = sqlite3.connect("my_database.db")
cur = conn.cursor() # Used to execute SQL commands & fetch results
# Insert all db related actions here
conn.close()
```

Create a table

```python
cur.execute("""
CREATE TABLE IF NOT EXISTS sales (
    id INTEGER PRIMARY KEY,
    product TEXT,
    quantity INTEGER,
    price REAL
)
""")
```

Insert data

```python
cur.execute("INSERT INTO sales (product, quantity, price) VALUES (?, ?, ?)",
            ('Widget', 5, 19.99))
conn.commit() # Essential to save changes
```

conn methods:
- conn.cursor() - creates a new cursor object for running SQL commands
- conn.commit() - Saves (commits) all pending changes to the database
- conn.rollback() - Reverts changes since the last commit (if an error occurred)
- conn.close() - Closes the connection safely
- conn.execute(sql, parameters=()) - Executes a SQL command directly (creates a temporary cursor internally)
- conn.executemany(sql, seq_of_parameters) - Executes the same SQL command for multiple sets of parameters
- conn.executescript(sql_script) - Executes multiple SQL statements separated by semicolons; no need for commits between them
- conn.total_changes - Property showing total number of database rows modified by the connection
- conn.isolation_level - Controls transaction behavior (e.g. 'DEFERRED', 'IMMEDIATE', 'EXCLUSIVE', or None for autocommit)
- conn.row_factory - Lets you change how query results are returned (e.g. as dicts instead of tuples)


cur methods:
- cur.execute(sql, parameters=()) - Executes a single SQL command
- cur.executemany(sql, seq_of_parameters) - Executes the same SQL for many rows
- cur.executescript(sql_script) - Executes multiple SQL statements at once
- cur.fetchone() - Fetches the next single row from results
- cur.fetchmany(size) - Fetches the next N rows (as a list of tuples)
- cur.fetchall() - Fetches all the remaining rows
- cur.close()
- cur.description - Metadata about the last query's columns (list of tuples)
- cur.lastrowid - Row ID of the last inserted record (if table has INTEGER PRIMARY KEY)
- cur.rowcount - Number of rows affected by last operation (for INSERT/UPDATE/DELETE)

# Demos:
cur.execute("""
CREATE TABLE employees (
    id INTEGER PRIMARY KEY,
    name TEXT,
    dept TEXT,
    salary REAL
)
""")

## Insert one record with parameters
cur.execute("INSERT INTO employees (name, dept, salary) VALUES (?, ?, ?)",
            ("Alice", "HR", 55000))

Note: This only works for data values, not for table or column names
If trying to insert table or column names dynamically, use f-strings

## Retrieve data using a parameterized WHERE clause
dept_name = "HR"
cur.execute("SELECT * FROM employees WHERE dept = ?", (dept_name,))
print(cur.fetchall())

# Execute Many
data = [
    ("Bob", "Finance", 72000),
    ("Charlie", "IT", 68000),
    ("Diana", "Marketing", 60000)
]

cur.executemany("INSERT INTO employees (name, dept, salary) VALUES (?, ?, ?)", data)
con.commit()

# Execute Script
cur.executescript("""
DROP TABLE IF EXISTS departments;

CREATE TABLE departments (
    id INTEGER PRIMARY KEY,
    name TEXT
);

INSERT INTO departments (name) VALUES ('HR');
INSERT INTO departments (name) VALUES ('Finance');
INSERT INTO departments (name) VALUES ('IT');
""")

cur.execute("SELECT * FROM departments")
print(cur.fetchall())


### sqlite3.connect()

```python
sqlite3.connect("data.db", timeout=10, detect_types=sqlite3.PARSE_DECLTYPES)
```

* `timeout`: how long to wait if DB is locked
* `detect_types`: auto-convert Python types (dates, etc.)

---

### sqlite3.Row (for dictionary-like access)

Lets you access columns by name instead of index.

```python
con.row_factory = sqlite3.Row
cur = con.cursor()
cur.execute("SELECT * FROM employees")
row = cur.fetchone()
print(row["name"], row["salary"])
```

No need to remember column order.

---

### sqlite3.register_adapter() / sqlite3.register_converter()

Lets you store and retrieve **custom Python types** (e.g., `datetime`, `Decimal`).

```python
import datetime, sqlite3

sqlite3.register_adapter(datetime.date, lambda d: d.isoformat())
sqlite3.register_converter("DATE", lambda s: datetime.date.fromisoformat(s.decode()))
con = sqlite3.connect("data.db", detect_types=sqlite3.PARSE_DECLTYPES)
```

✅ Useful when analysis involves date/time or numeric precision types.

---

### **4️⃣ sqlite3.complete_statement()**

Checks if a multi-line SQL statement is complete (e.g., for interactive shells or script parsing).

```python
sqlite3.complete_statement("SELECT * FROM employees;")  # True
sqlite3.complete_statement("SELECT * FROM employees")   # False
```

---

### **5️⃣ sqlite3.version / sqlite3.sqlite_version**

Inspect version info.

```python
print(sqlite3.version)         # Python’s sqlite3 module version
print(sqlite3.sqlite_version)  # Underlying SQLite engine version
```

---

### **6️⃣ sqlite3.Error and its subclasses**

For error handling and debugging.

```python
try:
    cur.execute("SELECT * FROM non_existent_table")
except sqlite3.OperationalError as e:
    print("Error:", e)
```

Common subclasses:

* `sqlite3.OperationalError`
* `sqlite3.IntegrityError`
* `sqlite3.ProgrammingError`

---

### **7️⃣ Context manager pattern (auto commit/close)**

You can use a connection as a `with` block to simplify cleanup.

```python
with sqlite3.connect("data.db") as con:
    cur = con.execute("SELECT COUNT(*) FROM employees")
    print(cur.fetchone())
```

✅ Automatically commits on success or rolls back on exception.

---

### **8️⃣ Connection iterability**

You can iterate directly over a connection — it implicitly runs a cursor under the hood.

```python
for row in con.execute("SELECT name, salary FROM employees"):
    print(row)
```

---

### **9️⃣ Row counting / last insert info**

Beyond `cur.lastrowid`, you can check:

```python
print(con.total_changes)  # total number of rows changed since connection opened
```

---

### **10️⃣ Load an external SQLite extension (rare but powerful)**

```python
con.enable_load_extension(True)
con.load_extension("/usr/local/lib/mod_spatialite.dylib")
```

✅ Used when working with spatial or statistical SQLite extensions (e.g., SpatiaLite, math functions).

---

### **11️⃣ Backup an existing database**

Copy contents to another file safely.

```python
with sqlite3.connect("source.db") as src, sqlite3.connect("backup.db") as dest:
    src.backup(dest)
```

---

### **12️⃣ Serialize the database (in-memory use)**

Transfer an in-memory database to disk.

```python
mem_con = sqlite3.connect(":memory:")
file_con = sqlite3.connect("file.db")
mem_con.backup(file_con)
```

---

### **13️⃣ Access query metadata easily**

```python
cur.execute("SELECT * FROM employees")
cols = [desc[0] for desc in cur.description]
print(cols)
```

✅ Handy for analysts building quick Pandas-like reports manually.

---

### **14️⃣ Detect & manage transaction state**

```python
print(con.in_transaction)  # True if a transaction is active
```

---

### **15️⃣ Working with `detect_types` for type inference**

Use `sqlite3.PARSE_DECLTYPES` or `sqlite3.PARSE_COLNAMES` when you want automatic Python type conversion.

```python
con = sqlite3.connect("data.db", detect_types=sqlite3.PARSE_DECLTYPES)
```

---

✅ **Summary: Analyst-useful `sqlite3` utilities**

| Category           | Examples                                                 |
| ------------------ | -------------------------------------------------------- |
| Row access         | `sqlite3.Row`, `.row_factory`                            |
| Type conversion    | `register_adapter`, `register_converter`, `detect_types` |
| Error handling     | `sqlite3.Error`, `OperationalError`, etc.                |
| Context management | `with sqlite3.connect(...)`                              |
| Metadata           | `.description`, `.total_changes`, `.in_transaction`      |
| Maintenance        | `.backup()`, `.enable_load_extension()`                  |
| Info               | `sqlite3.version`, `sqlite3.sqlite_version`              |

---
