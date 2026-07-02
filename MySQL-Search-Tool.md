# MySQL Search Tool — User Guide

## What this tool does

This tool **runs an SQL query in a MySQL database** and gives back the results for your flows. This natural-language SQL tool has safety checks has safety checks to stop dangerous database actions, especially when you use it as a **read-only mode**.  

## Inputs

The tool requires **one thing** as input parameter:

- **SQL query**
  - A single SQL statement
  - Written exactly as you would send to a database
  - Example: `SELECT * FROM users LIMIT 10`

⚠️ You also need to define next variables inside flow's domain:
```
{
    "DB_URI":"uri-to-mysql-database",
    "READ_ONLY": true/false
}
```

Examples of database URI: 
```
DB_URI = "mysql+pymysql://username:password@host.docker.internal:3306/mydatabase"
DB_URI = "mysql+pymysql://root:secret@mysql_container:3306/mysql"
```

## How access is controlled

- The database connection is defined internally by the system
- A special **read-only mode** may be enabled to ensure safe LLM SQL integration
- In read-only mode:
  - **Only `SELECT` queries are allowed**
  - Any attempt to modify data will be blocked

## What this tool can do

- Run `SELECT` for safe AI data extraction from database tables
- Run other SQL commands **only if read-only mode is disabled**
- Return query results as structured data
- Inform you when a query succeeds but returns no data
- Block unsafe or malformed queries

## What this tool cannot do

- Run multiple SQL statements at once
- Execute empty SQL queries
- Bypass read-only restrictions
- Automatically fix SQL errors
- Validate database schema correctness

## Result formats

Depending on the query, the tool returns one of the following:

### Query returns data
- A list of rows
- Each row is returned as key–value pairs (column name → value)

Example (conceptual):
```
[
{ "id": 1, "name": "Alice" },
{ "id": 2, "name": "Bob" }
]
```

### Query returns no rows
```
Query "<your query>" executed successfully, but returned no rows.
```

### Query modifies data (non-read-only mode only)
```
Query "<your query>" executed successfully. X row(s) affected.
```

## Possible errors and what they mean

### Empty query

**Message:**
```
Empty SQL query.
```

**Meaning:**
- No SQL command was provided

### Multiple statements detected

**Message:**
```
Multiple statements are not allowed.
```

**Meaning:**
- The tool allows only one SQL command per request
- Queries separated by `;` are rejected

### Invalid SQL syntax

**Message:**
```
Invalid SQL syntax.
```

**Meaning:**
- The query could not be parsed
- There may be a syntax error

### Read-only restriction

**Message:**
```
Only SELECT queries are allowed in read-only mode (got <COMMAND>).
```

**Meaning:**
- The system is in read-only mode
- Commands like `INSERT`, `UPDATE`, `DELETE`, `DROP` are blocked

### Database execution error

**Message:**
```
{ "error": "<database error message>" }
```

**Meaning:**
- The database rejected the query
- Possible causes:
  - Table or column does not exist
  - Permission denied
  - Connection issue

## Safety notes

- To support security of enterprise database only **one SQL statement** is allowed per request
- Read-only mode strictly limits what your LLM agents can do
- All queries are validated before execution
- Errors are returned instead of crashing the system

## When to use this tool

Use this tool during multi agent orchestration when you:
- Need to search or retrieve data from MySQL
- Want controlled and validated database access
- Are working in a read-only or restricted environment
- Need structured query results

## When NOT to use this tool

Avoid using this tool when you:
- Need to run multiple SQL commands at once
- Want bulk data modifications in read-only mode
- Need schema migration or admin-level operations
- Want automatic query optimization or correction