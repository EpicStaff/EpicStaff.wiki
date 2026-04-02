# **CLI Executor Tool**

## What this tool does

This tool **runs a command in the system command line** gives back the result for your agentic workflows.

It shows:
- What the command printed normally (output)
- What errors the command produced (if any)

Both are always returned, even if the command fails.

## Inputs

The tool requires **one thing**:

- **Command**
  - A text command exactly as you would type it in a terminal
  - Examples: file operations, checks, simple utilities

## What this tool can do

- Run command-line instructions during multi agent orchestration
- Capture normal output from commands
- Capture error messages from commands
- Help inspect system behavior or tool responses
- Work with scripts, utilities, and shell commands

## What this tool cannot do

- Guarantee command safety
- Automatically fix command errors
- Decide whether a command is dangerous
- Prevent long-running or blocking commands
- Validate command correctness before execution

## How results are shown

The tool always returns two sections:
```
STDOUT:
<normal command output>

STDERR:
<error messages>
```

- **STDOUT** — what the command successfully printed
- **STDERR** — warnings, errors, or failure messages

Even if one section is empty, both are still shown.

## Examples (conceptual)

Running a command that lists files:
```
STDOUT:
file1.txt
file2.txt

STDERR:
```

Running a command with an error:
```
STDOUT:

STDERR:
command not found
```

## Possible errors and what they mean

### Command execution error
**Message:**
```
STDERR:
<error text>
```

**Meaning:**
- The command is invalid
- The command does not exist
- The command failed during execution

### Unexpected error

**Message:**
```
Unexpected exception occurred: ...
```

**Meaning:**
- A system-level error happened
- The command could not be started
- The environment blocked execution

## Safety notes

- Commands are executed **exactly as provided**
- Incorrect commands can:
  - Delete files
  - Modify system state
  - Expose sensitive data
- This tool does **not** restrict or sandbox commands

Use only trusted commands.

## When to use this tool

Use this tool when you:
- Need to run a system command
- Want to inspect command output
- Are debugging scripts or tools
- Need both output and error information

## When NOT to use this tool

Avoid using this tool when:
- The command source is untrusted
- You are unsure what the command does
- You need guaranteed safe execution
- You want automatic error handling or retries