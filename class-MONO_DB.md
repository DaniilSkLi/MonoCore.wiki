**MONO_DB** - is a static mono core class for communicating with the database.  
Uses PDO.

### Functions  
* [getPDO](#getPDO)
* [table](#table)
  * [sql](#table_sql)
  * [get](#table_get)
  * [where](#table_where)
  * [first](#table_first)
  * [value](#table_value)
  * [orderBy](#table_orderBy)

***

### getPDO
Gets a PDO object

### table
It has one parameter - the name of the table.  
Returns the class for interacting with the specified table.

### <a name="table_sql">Table => sql</a>
Get the generated sql string.

### <a name="table_get">Table => get</a>
Executes a sql query and returns a value.

### <a name="table_where">Table => where</a>
Specifies conditions for sql query.  
2 parameters: column and value.

### <a name="table_first">Table => first</a>
Works like [get](#table_get), but only returns the first value.

### <a name="table_value">Table => value</a>
Works like [first](#table_first), but only returns the value.

### <a name="table_orderBy">Table => orderBy</a>
Allows you to select the sort order for data from the database.  
2 Parameters: relative to which column the sorting and the second - "desc" or "asc" sorting. Specify true or false. True = desc; False = asc. Optional, defaults to false - asc sort.
