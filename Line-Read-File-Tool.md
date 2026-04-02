# Line Read File Tool

## What this tool does

This tool **reads and displays specific lines from a text file**.

You can:
- Read **one line**
- Read **multiple lines starting from a given line**
- Read **from a line to the end of the file**

Each returned line is shown together with its **line number**.

## Where files can be read from

All files must be located inside a **permitted folder** defined by the system.

- This folder is controlled by the environment variable  
  **`CONTAINER_SAVEFILES_PATH`**
- If not configured, the current working folder is used

Only files inside this folder or its subfolders can be read.

## Inputs

The tool requires **at least two things**to run in your agentic workflows:

1. **File path**
   - Path to an existing text file
   - Relative to the allowed folder

2. **Starting line number**
   - The line where reading should begin
   - Line numbers start at **1**, not 0

Optional:

3. **Number of lines**
   - How many lines to read
   - If omitted, lines are read until the end of the file
   - If set to `0`, it is treated the same as “read to the end”

## What this tool can do

- Read one or more lines from a text file
- Display line numbers alongside content
- Read safely inside restricted environments during multi agent orchestration
- Prevent access to system or external folders

## What this tool cannot do

- Modify file contents
- Read binary (non-text) files reliably
- Read lines before line 1
- Read files outside the allowed directory

## Examples (conceptual)

Reading a single line:
```
5: server_port=8080
```

Reading multiple lines:
```
10: user=admin
11: password=secret
12: timeout=30
```

Reading from a line to the end of the file:
```
42: end=true
43: cleanup=yes
```

## Possible errors and what they mean

### No permission to read file

**Message:**
```
Given filepath doesn't have access to the specified directory.
```

**Meaning:**
- The file is outside the allowed folder
- Or reading is not permitted in that location

### File not found

**Message:**
```
File <name> not found.
```

**Meaning:**
- The file does not exist
- The path is incorrect

### Invalid starting line number

**Message:**
```
Line number should be at least 1...
```

**Meaning:**
- Line numbers start at 1
- Zero or negative values are not allowed

### Invalid number of lines

**Message:**
```
Number of lines argument has to be positive...
```

**Meaning:**
- The number of lines must be greater than zero
- Negative values are not accepted

### Line number out of range

**Message:**
```
Line number X is out of the <file> range...
```

**Meaning:**
- The file does not contain that many lines

### No lines found

**Message:**
```
No lines found starting from the specified line number...
```

**Meaning:**
- The starting line exists, but no readable content follows

### Unexpected error

**Message:**
```
Didn't manage to read the file. Unexpected exception occurred: ...
```

**Meaning:**
- A system or filesystem error occurred
- The file may be locked or unreadable

## Safety notes

- The tool is **read-only**
- Files are not modified in any way
- Access outside the permitted folder is blocked for your LLM agents
- Line numbers are validated to prevent errors

## When to use this tool

Use this tool when you:
- Need to inspect specific lines in a file
- Want to debug configuration or logs
- Need line numbers for reference
- Want a safe, read-only operation

## When NOT to use this tool

Avoid using this tool when you:
- Need to edit or write files
- Want the entire file content at once
- Are working with binary files