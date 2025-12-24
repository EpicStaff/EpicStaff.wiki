# **Append File Tool**

## What this tool does

This tool **adds text to the end of an existing file**.  
It does **not replace** the file — it only appends new text at the bottom.

It is designed to work safely inside a limited folder and **will not write anywhere else**.

## Where files are saved

All files must be located inside a **permitted folder** defined by the system.

- This folder is controlled by the environment variable  
  **`CONTAINER_SAVEFILES_PATH`**
- If not configured, the current working folder is used

You can only append text to files **inside this folder or its subfolders**.

## Inputs

The tool requires two things:

1. **File path**
   - Path to an existing file
   - Relative to the allowed folder
2. **Text**
   - The text you want to add to the file
   - A new line is added automatically

## What this tool can do

- Append text to an existing file
- Keep the original content unchanged
- Work safely inside restricted environments (e.g., containers)
- Prevent accidental or malicious access to system files

## What this tool cannot do

- Create new files
- Create folders
- Overwrite existing content
- Write outside the allowed directory
- Edit text in the middle of a file

## Examples (conceptual)
Appending a message to a log file:

```
Process completed successfully
```


The message will appear at the **end of the file**, on a new line.

## Possible errors and what they mean

### File not found

**Message:**
```
File <name> not found.
```


**Meaning:**
- The file is outside the allowed folder
- Or the system does not allow writing to that location

### Unexpected error

**Message:**
```
Didn't manage to append to a file. Unexpected exception occurred: ...
```

**Meaning:**
- Something went wrong that the tool did not expect
- Could be filesystem issues, encoding problems, or system restrictions

## Safety notes

- The tool blocks access to system folders
- Attempts to use paths like `../` are automatically rejected
- This prevents accidental data loss or security issues

## When to use this tool

Use this tool when you:
- Already have a file
- Want to **add information to the end**
- Need a safe and controlled way to store text


If you want a version that:
- Creates files automatically
- Creates missing folders
- Replaces file contents
- Allows editing existing text

Those features can be added — just ask.