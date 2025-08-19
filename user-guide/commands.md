# Command Reference

This document provides a comprehensive list of all commands available in Harper.

## Basic Commands

### Chat Commands
- `/help` - Show help message
- `/exit` or `/quit` - Exit the application
- `/clear` - Clear the terminal
- `/history` - Show command history

### Session Management
- `/save [name]` - Save current session
- `/load [name]` - Load a saved session
- `/sessions` - List all saved sessions
- `/delete [name]` - Delete a saved session

### AI Interaction
- `/model [name]` - Switch AI model
- `/temperature [0.0-1.0]` - Set temperature
- `/max_tokens [number]` - Set max tokens
- `/system [prompt]` - Set system prompt

## Advanced Commands

### File Operations
- `/read [path]` - Read file content
- `/write [path] [content]` - Write to file
- `/append [path] [content]` - Append to file
- `/find [pattern] [path]` - Find files

### Shell Integration
- `!command` - Execute shell command
- `!!` - Repeat last command
- `!$` - Last argument of previous command
- `!^` - First argument of previous command

### Web Search
- `/search [query]` - Web search
- `/google [query]` - Google search
- `/ddg [query]` - DuckDuckGo search
- `/wikipedia [query]` - Search Wikipedia

## Configuration Commands

### Profile Management
- `/config show` - Show current configuration
- `/config set [key] [value]` - Set config value
- `/config get [key]` - Get config value
- `/config reset` - Reset to defaults

### Provider Settings
- `/provider list` - List available providers
- `/provider set [name]` - Set provider
- `/provider info [name]` - Show provider info
- `/provider test [name]` - Test provider connection

## Utility Commands

### Code Execution
- `/python [code]` - Run Python code
- `/javascript [code]` - Run JavaScript
- `/bash [command]` - Run bash command
- `/sql [query]` - Run SQL query

### Data Processing
- `/json [data]` - Format JSON
- `/yaml [data]` - Format YAML
- `/csv [data]` - Format CSV
- `/table [data]` - Format as table

## Examples

### Basic Usage
```
/help
!ls -la
/search latest rust features
```

### Code Example
```
Write a Python function to calculate factorial

/python
def factorial(n):
    return 1 if n == 0 else n * factorial(n-1)

print(factorial(5))
```

### File Operations
```
/write hello.txt "Hello, World!"
/read hello.txt
```

## Keyboard Shortcuts

### Navigation
- `Ctrl+C` - Cancel current operation
- `Ctrl+D` - Exit (when on empty line)
- `Ctrl+L` - Clear screen
- `Ctrl+R` - Search history

### Text Editing
- `Ctrl+A` - Move to beginning of line
- `Ctrl+E` - Move to end of line
- `Ctrl+U` - Clear line before cursor
- `Ctrl+K` - Clear line after cursor

## Notes
- Commands are case-insensitive
- Use quotes for arguments with spaces
- Most commands support `--help` for more information
- Check `/help [command]` for command-specific help
