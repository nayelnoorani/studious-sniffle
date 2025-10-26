| `fastparquet.write()`                       | Write a pandas DataFrame to a Parquet file. |
| `fastparquet.ParquetFile()`                 | Open or inspect an existing Parquet file. |
| `ParquetFile.to_pandas()`                   | Load the Parquet file contents into a pandas DataFrame. |
| `ParquetFile.iter_row_groups()`             | Iterate through row groups as smaller pandas DataFrames. |
| `ParquetFile.to_arrow()`                    | Convert the Parquet file into a PyArrow table. |
| `ParquetFile.columns`                       | List column names available in the Parquet file. |
| `ParquetFile.count`                         | Return the number of rows in the Parquet file. |
| `ParquetFile.row_groups`                    | Access metadata for each row group in the Parquet file. |
| `ParquetFile.file_scheme`                   | Show whether the file is a simple file or part of a directory partition. |
| `ParquetFile.to_delayed()`                  | Convert Parquet data into Dask delayed objects for parallel reads. |
| `fastparquet.util.stats()`                  | Display or compute statistics for Parquet file columns. |
| `fastparquet.util.check_column_names()`     | Validate column names for Parquet compatibility. |
| `fastparquet.writer.write()`                | Lower-level function for custom Parquet writing control. |
| `fastparquet.writer.make_metadata()`        | Build file metadata programmatically. |
| `fastparquet.reader.read_row_group()`       | Read a specific row group from a Parquet file. |
| `fastparquet.reader.read_col()`             | Read a single column or subset of columns. |
| `fastparquet.reader.read_thrift()`          | Load low-level Parquet Thrift metadata. |
| `fastparquet.reader.read_common_metadata()` | Read shared `_common_metadata` for partitioned datasets. |
| `fastparquet.reader.read_metadata()`        | Load full metadata from Parquet file headers. |
| `fastparquet.writer.make_part_file()`       | Write a single partition file manually. |
| `fastparquet.writer.make_partitions()`      | Write partitioned Parquet dataset from DataFrame. |
| `fastparquet.api.ParquetFile()`             | Shortcut to open a Parquet file (same as top-level). |
| `fastparquet.api.write()`                   | Shortcut to write a DataFrame to Parquet. |
| `fastparquet.api.write_metadata()`          | Write only metadata (no data) to disk. |
| `fastparquet.api.metadata()`                | Read only file metadata without loading data. |
| `fastparquet.api.ParquetFile.schema`        | View the full Parquet schema (field types and structure). |

---

### 🧱 **What Parquet Is**

Parquet is a **columnar, binary file format** designed for efficient storage and retrieval of tabular data.
It was developed in the Hadoop ecosystem and is now used widely across tools like **Pandas**, **Spark**, **DuckDB**, **Polars**, **Snowflake**, and **BigQuery**.

---

### 🚀 **Where Parquet Shines**

| Strength                | Why It Matters                                                                           |
| ----------------------- | ---------------------------------------------------------------------------------------- |
| **Columnar storage**    | Reads only the needed columns — perfect for analytics where you query subsets of fields. |
| **Highly compressed**   | Smaller files than CSV or JSON due to built-in compression and encoding.                 |
| **Fast I/O**            | Greatly reduces disk read time, especially for large datasets.                           |
| **Schema and metadata** | Stores data types and structure, preserving precision and making reads consistent.       |
| **Interoperable**       | Natively supported by most analytics engines (Pandas, DuckDB, Spark, Arrow, etc.).       |
| **Splittable**          | Ideal for parallel processing and distributed environments.                              |

---

### ⚠️ **Where to Avoid Parquet**

| Limitation                               | Why It’s a Problem                                                                 |
| ---------------------------------------- | ---------------------------------------------------------------------------------- |
| **Small datasets**                       | Compression and metadata overhead add unnecessary complexity; CSV is simpler.      |
| **Row-by-row updates**                   | Parquet isn’t designed for frequent edits — best for append-only or batch updates. |
| **Streaming writes**                     | Not suitable for continuous real-time data ingestion.                              |
| **Non-tabular or nested JSON-like data** | It supports nesting, but simpler formats (JSON, Avro) may be easier to work with.  |
| **Human readability**                    | Parquet is binary — you can’t “open and read” it easily like a CSV.                |

---

### 💡 **Bottom Line**

Use **Parquet** for:

* Large, structured, analytical datasets
* Querying subsets of columns
* Interoperable storage across modern analytics tools

Avoid it for:

* Small, frequently updated, or human-editable data

---
