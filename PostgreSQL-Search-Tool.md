# PostgreSQL Search Tool

## What this tool does

This tool **runs an SQL query against a PostgreSQL database** and returns the results.

It is designed with **safety checks** to prevent dangerous or unintended database operations, especially when running in **read-only mode**.

## Inputs

The tool requires **one thing**:

- **SQL query**
  - A single SQL statement
  - Written exactly as you would send to the database
  - Example: `SELECT * FROM customers LIMIT 10`

⚠️ You also need to define next variables inside flow's domain:
```
{
    "DB_URI":"uri-to-postgresql-database",
    "READ_ONLY": true/false
}
```

Examples of database URI: 
```
DB_URI = "postgresql+psycopg2://username:password@host.docker.internal:5432/mydatabase"
DB_URI = "postgresql+psycopg2://postgres:secret@pg_container:5432/postgres"
```

## How access is controlled

- The database connection is defined internally by the system
- You can turn on a read-only mode to ensure safe LLM SQL integration


### Read-only mode rules

If read-only mode is enabled:
- Only `SELECT` queries are allowed
- Any attempt to modify data (INSERT, UPDATE, DELETE, DROP) is blocked
- You will receive a message indicating the restriction

If read-only mode is disabled:
- The tool may execute other SQL commands
- Operations like INSERT, UPDATE, or DELETE are allowed depending on system configuration

## What this tool can do

- Execute `SELECT` queries for safe AI data extraction from database tables
- Execute other SQL commands if read-only mode is disabled
- Return query results as structured data
- Inform you when a query succeeds but returns no rows
- Block unsafe or malformed queries

## What this tool cannot do

- Execute multiple SQL statements at once
- Execute empty SQL queries
- Bypass read-only restrictions
- Automatically fix SQL syntax errors
- Validate database schema correctness

## Result formats

### Query returns data
- A list of rows
- Each row is returned as key–value pairs (column name → value)

Example:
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
- Only one SQL statement is allowed per execution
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
- Commands like INSERT, UPDATE, DELETE, or DROP are blocked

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

- To ensure security of enterprise database AI integration only one SQL statement is allowed per request
- Read-only mode strictly limits database changes
- Queries are validated before execution
- Errors are returned instead of crashing the system

## When to use this tool

Use this tool when you:
- Need to search or retrieve data from PostgreSQL
- Want to build database workflow automation with safe and controlled database access
- Are working in a read-only or restricted environment
- Need structured query results

## When NOT to use this tool

Avoid using this tool when you:
- Need to run multiple SQL commands at once
- Want to perform bulk data modifications in read-only mode
- Need schema migration or admin-level operations
- Require automatic query optimization or correction