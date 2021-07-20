# INFO statement

A simple print statement that will be displayed in the log as the `.arg` file is parsed. The `"message string"` argument is required to be surrounded by double-quotes.

## Usage
```cmd
INFO <"message string">
```

### Issues

Many control characters will not show up correctly in the log, even if the character escape is valid. This includes newlines, carriage returns, tabs, etc.

### Character escapes


## Example
```cmd
INFO "This is an example message"
```
