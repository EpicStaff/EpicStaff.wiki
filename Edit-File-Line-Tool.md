# Edit File Line Tool

## What this tool does

This tool **edits a specific line inside an existing text file**.

It replaces the content of **one exact line** with new text, while keeping the rest of the file unchanged.  
It also performs a safety check to make sure the line contains what you expect before changing it.

## Where files can be edited

All files must be located inside a **permitted folder** defined by the system.

- This folder is controlled by the environment variable  
  **`CONTAINER_SAVEFILES_PATH`**
- If not configured, the current working folder is used

Only files inside this folder or its subfolders can be edited.

## Inputs

The tool requires **four things** to run in your agentic workflows: 

1. **File path**
   - Path to an existing file
   - Relative to the allowed folder

2. **Line number**
   - The line you want to change
   - Line numbers start at **1**, not 0

3. **Expected text**
   - The text you believe is currently on that line
   - Used as a safety check to avoid editing the wrong line

4. **New text**
   - The text that will replace the existing line

## What this tool can do

- Edit a single line in a text file
- Ensure the correct line is being changed
- Protect files outside the allowed directory
- Prevent accidental edits to unexpected content
- Fully replace the selected line

## What this tool cannot do

- Edit multiple lines at once
- Insert new lines (only replace existing ones)
- Edit part of a line (the entire line is replaced)
- Create new files
- Edit files outside the allowed directory

## Examples (conceptual)

Replacing a configuration value on line 5:

- Line 5 currently contains:
```
enabled=false
```

- You replace it with:
```
enabled=true
```
Only that line is changed. Everything else stays the same.

## Possible errors and what they mean

### No permission to edit file

**Message:**
```
Given filepath doesn't have access to the specified directory.
```

**Meaning:**
- The file is outside the allowed folder
- Or editing is not permitted in that location

### Error reading the file

**Message:**
```
There was an error reading the file <name>: ...
```

**Meaning:**
- The file does not exist
- The file is locked or inaccessible
- The file encoding is not supported

### Line number out of range

**Message:**
```
Line number X is out of the file's range.
The file has Y lines. The first line is line 1.
```

**Meaning:**
- The specified line number does not exist in the file

### Expected text does not match

**Message:**
```
Expected text does not match the text on line X.
```

**Meaning:**
- The content of the line is different than expected
- The file may have changed since you last checked it
- This prevents accidental edits to the wrong content

### Error writing to the file

**Message:**
```
There was an error writing to file <name>: ...
```

**Meaning:**
- The file is read-only
- The disk is full
- The system blocked the write operation

## Safety notes

- The tool edits files **in place**
- Incorrect line numbers will not modify the file
- Content validation helps prevent mistakes for your LLM agents.
- Access outside the permitted folder is blocked

## When to use this tool

Use this tool when you:
- Need to change one specific line
- Want protection against accidental edits
- Are working with configuration or text files
- Need precise and controlled file modifications

## When NOT to use this tool

Avoid using this tool when you:
- Need to edit multiple lines
- Want to insert or remove lines
- Need to edit partial text within a line
- Want to create or delete files