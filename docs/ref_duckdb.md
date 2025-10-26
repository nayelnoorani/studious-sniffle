| `duckdb.connect()`               | Create or open a DuckDB database connection.    |
| `Connection.cursor()`.           | Return a new cursor object (rarely needed; connection itself is cursor-like). |
| `Connection.execute()`           | Run a single SQL statement. |
| `Connection.executemany()`       | Execute the same SQL statement for multiple parameter sets. |
| `Connection.fetchall()`          | Fetch all rows from the last executed query. |
| `Connection.fetchone()`          | Fetch one row from the result set. |
| `Connection.fetch_df()`          | Return query results as a pandas DataFrame. |
| `Connection.fetch_arrow_table()` | Return query results as a PyArrow table. |
| `Connection.sql()`               | Run a SQL query and return a DuckDB relation object. |
| `Connection.register()`          | Register a pandas DataFrame, Arrow table, or other object as a temporary table. |
| `Connection.unregister()`        | Remove a previously registered table or view. |
| `Connection.table()`             | Reference an existing DuckDB table as a relation. |
| `Connection.from_df()`           | Create a DuckDB relation from a pandas DataFrame. |
| `Connection.from_arrow()`        | Create a DuckDB relation from an Arrow table. |
| `Connection.from_parquet()`      | Create a relation directly from a Parquet file. |
| `Connection.install_extension()` | Download and install a DuckDB extension. |
| `Connection.load_extension()`    | Load an installed DuckDB extension into the current session. |
| `Connection.close()`             | Close the database connection. |
| `Connection.commit()`            | Commit current transaction (mostly implicit in DuckDB). |
| `Connection.rollback()`          | Roll back the current transaction. |
| `Connection.execute_many()`      | Alias for `executemany()` (run same SQL over many parameter sets). |
| `duckdb.read_csv()`              | Read a CSV file directly into a DuckDB relation. |
| `duckdb.read_parquet()`          | Read a Parquet file directly into a DuckDB relation. |
| `duckdb.query()`                 | Run a quick SQL query and return a relation. |
| `duckdb.sql()`                   | Top-level function to execute SQL without explicitly creating a connection.|
| `duckdb.from_df()`               | Create a relation from a pandas DataFrame (shortcut). |
| `duckdb.from_arrow()`            | Create a relation from a PyArrow table (shortcut). |
| `duckdb.values()`                | Create a relation from inline Python values. |
| `duckdb.install_extension()`     | Install an extension globally (e.g., `spatial`, `httpfs`). |
| `duckdb.load_extension()`        | Load an installed extension globally. |
| `duckdb.version()`               | Return the current DuckDB version string. |
