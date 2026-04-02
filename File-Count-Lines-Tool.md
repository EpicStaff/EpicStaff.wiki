 File Count Lines Tool

## What this tool does

This tool **counts how many lines a text file contains**.

It works with many different text formats and automatically tries to detect the correct text encoding before reading the file.

## Where files can be read from

All files must be located inside a **permitted folder** defined by the system.

- This folder is controlled by the environment variable  
  **`CONTAINER_SAVEFILES_PATH`**
- If not configured, the current working folder is used

Only files inside this folder or its subfolders can be read.

## Inputs

The tool requires **one thing** to run in your agentic workflows:

- **File path**
  - Path to an existing file
  - Relative to the allowed folder

## What this tool can do

- Count the number of lines in a text file
- Automatically detect common text encodings
- Work with many language and regional formats
- Safely read files in restricted environments during multi agent orchestration

## What this tool cannot do

- Read binary (non-text) files
- Count lines in directories
- Modify file contents
- Read files outside the allowed directory

## Examples (conceptual)

Counting lines in a file:
```
Total lines: 245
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
The file cannot be found, probably it doesn't exist
```

**Meaning:**
- The file path is incorrect
- The file was deleted or moved

### Path is a directory

**Message:**
```
The provided path is a directory, not a file name
```

**Meaning:**
- A folder path was provided instead of a file

### File is not readable text

**Message:**
```
The file cannot be read as it may be a binary or non-text file
```

**Meaning:**
- The file is not a text file
- Or it uses an unsupported encoding

### Unexpected error

**Message:**
```
Didn't manage to read a file. Unexpected exception occurred: ...
```

**Meaning:**
- A system or filesystem error occurred
- The file may be locked or corrupted

## Safety notes

- The tool does **not** modify files
- It only reads file contents line by line
- Access outside the permitted folder is blocked
- Binary and unsafe files are automatically rejected

## When to use this tool

Use this tool when you:
- Need to know how many lines a file contains
- Are working with text or configuration files
- Want a safe read-only operation
- Are unsure about the file’s encoding

## When NOT to use this tool

Avoid using this tool when you:
- Need to process binary files
- Want file content instead of line count
- Need directory statistics instead of file data