| `pyarrow.parquet.write_table()`            | Write a PyArrow Table to a Parquet file. |
| `pyarrow.parquet.write_metadata()`         | Write Parquet file metadata separately. |
| `pyarrow.parquet.write_to_dataset()`       | Write a Parquet dataset split into partitioned files. |
| `pyarrow.parquet.ParquetFile()`            | Open and inspect a Parquet file for reading. |
| `ParquetFile.read()`                       | Read the entire Parquet file into a PyArrow Table. |
| `ParquetFile.read_row_group()`             | Read a specific row group from the Parquet file. |
| `ParquetFile.read_columns()`               | Read one or more columns only. |
| `ParquetFile.metadata`                     | Access metadata object (schema, row groups, stats). |
| `ParquetFile.schema`                       | Access the Parquet file schema as a PyArrow Schema. |
| `pyarrow.parquet.read_table()`             | Read a Parquet file or directory into a PyArrow Table. |
| `pyarrow.parquet.read_metadata()`          | Load file metadata without reading data. |
| `pyarrow.parquet.read_schema()`            | Read only the schema definition from a Parquet file. |
| `pyarrow.parquet.read_row_group()`         | Read a single row group as a PyArrow Table. |
| `pyarrow.parquet.ParquetDataset()`         | Access multiple Parquet files as a unified dataset. |
| `pyarrow.parquet.write_table_properties()` | Write a table with explicit file properties (deprecated, use `write_table` options). |
| `pyarrow.parquet.read_pandas()`            | Read Parquet data and return a pandas DataFrame (legacy). |
| `pyarrow.parquet.write_pandas()`           | Write a pandas DataFrame to a Parquet file (legacy). |
| `pyarrow.parquet.ParquetWriter()`          | Incrementally write multiple tables into a single Parquet file. |
| `ParquetWriter.write_table()`              | Append a PyArrow Table to an open Parquet file. |
| `ParquetWriter.close()`                    | Close the Parquet writer and finalize the file. |
| `pyarrow.parquet.EncryptionConfiguration()`| Configure Parquet file encryption settings. |
| `pyarrow.parquet.FileMetaData`             | Class representing file-level metadata (row groups, schema, etc.). |
| `pyarrow.parquet.RowGroupMetaData`         | Metadata object describing one row group. |
| `pyarrow.parquet.ColumnChunkMetaData`      | Metadata for a specific column chunk. |
| `pyarrow.parquet.read_table(use_threads=True)`| Enable parallel reading for faster performance. |
| `pyarrow.parquet.read_table(filters=...)`     | Apply filters to read only subsets of data. |
| `pyarrow.parquet.write_table(compression='snappy')` | Write data using a specific compression codec. |
