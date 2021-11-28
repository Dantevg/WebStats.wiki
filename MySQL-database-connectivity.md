TODO

Since version 1.4, the plugin also supports getting data from a MySQL database.
Because plugins can use wildly different formats to store their data, WebStats'
configuration format is also very flexible.
For every table in the database to use, you can specify a list of conversion
functions, which will be executed one after the other. Currently, the
conversion functions available (with the arguments they take) are:
- `filter` (`column`, ...): only keeps columns which appear in the list of arguments.
- `remove` (`column`, ...): removes all columns which appear in the list of arguments.
- `rename` (`from-column`, `to-column`): renames the `from-column` column to `to-column`.
- `json` (`column`): extracts the JSON from column `column` and creates columns
  for all keys in the JSON object (the JSON needs to be an object, not an array)
- `key-value` (`key-column`, `value-column`): takes a key-value pair stored in
  two separate columns, makes a column for the key (with name `key-column`) and
  stores the value from the `value-column` in that column.
- `uuid` (`column`): converts the UUIDs in `column` to player names and renames
  the column to `player`.