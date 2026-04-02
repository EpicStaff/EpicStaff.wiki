# Natural Language to SQL Tool

## What this tool does

This text to **SQL tool** lets you ask your database in **plain english**. It automatically changes your words into SQL queries that run on a live database. You just describe what you want, and the AI SQL generator figures out how to get the data for your agentic workflows. 

## Inputs

The tool requires **one thing**:

- **Natural language request**
  - A plain English question or instruction
  - Example:
    - “Show me the last 10 users who signed up”
    - “How many orders were created this month?”

⚠️ You also need to set these variables inside the flow domain for the LLM SQL automation to work: 
```
{
    "DB_URI":"uri-to-mysql-or-postgresql-database",
    "OPENAI_API_KEY":"your-openai-key"
    "READ_ONLY": true/false
}
```

Examples of database URI: 
```
DB_URI = "postgresql+psycopg2://username:password@host.docker.internal:5432/mydatabase"
DB_URI = "postgresql+psycopg2://postgres:secret@pg_container:5432/postgres"

DB_URI = "mysql+pymysql://username:password@host.docker.internal:3306/mydatabase"
DB_URI = "mysql+pymysql://root:secret@mysql_container:3306/mysql"
```

## How access is controlled

- The database connection is defined internally by the system
- The tool may run in **read-only mode**

### Read-only mode rules

If read-only mode is enabled:
- The tool will **only read data**
- Any request that would change data is automatically rejected
- You will be informed that modifications are not allowed

If read-only mode is disabled:
- The tool may create, update, or delete data
- This depends on system configuration, not user choice

## What this tool can do

- Translate natural language into SQL
- Query a live MySQL database
- Return answers in plain text
- Respect read-only safety restrictions
- Automatically generate valid SQL queries
- Work as an nl2sql 

## What this tool cannot do

- Guarantee perfect interpretation of ambiguous requests
- Execute multiple database actions in one request
- Bypass read-only restrictions
- Explain or display the generated SQL
- Replace proper database access controls

## Examples (conceptual)

Request:
```
List all active users
```

Response:
```
Alice, Bob, Charlie
```

Request:
```
How many orders were placed today?
```

Response:
```
42
```

## Possible errors and what they mean

### Read-only restriction

**Message (example):**
```
I am in read-only mode and cannot modify the database.
```

**Meaning:**
- Your request would change database data
- The system is configured to prevent modifications

### Ambiguous or unclear request

**Message (example):**
```
I cannot determine what data you want.
```

**Meaning:**
- The request was too vague
- Try being more specific

### Database execution error

**Message (example):**
```
Table 'orders' does not exist
```

**Meaning:**
- The requested table or column is missing
- The database structure might be different than the SQL query expects

### Unexpected error

**Message (example):**
```
An unexpected error occurred while processing your request.
```

**Meaning:**
- A system, database, or connection issue occurred

## Safety notes

- The tool connects to a **live database**
- Read-only mode strictly stops database changes during multi agent orchestration
- All queries are generated and validated automatically
- Results are returned as plain text only

## When to use this tool

Use this tool when you:
- Don’t know SQL
- Need quick answers from a database using AI powered querying
- Want a conversational way to query data
- Are working in a restricted or read-only environment

## When NOT to use this tool

Avoid using this tool when you:
- Need precise control over SQL queries
- Want to inspect or tune query performance
- Need multi-step database operations
- Require guaranteed accuracy for complex logic