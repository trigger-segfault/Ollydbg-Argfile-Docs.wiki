# INFO statement

A simple print statement that will be displayed in the log as the `.arg` file is parsed. The `"message string"` argument is required to be surrounded by double-quotes.

## Usage
```cmd
INFO <"message string">
```

### Character escapes

The following character escapes are supported, however any control characters *(including tab)* will not display correctly in the log:

|Escape|Character|
|:-|:-|
|``\\``|Backslash ``\``|
|`\"`|Double-quote `"`|
|`\t`|Tab <kbd>TAB</kbd>|
|`\n`|New line <kbd>LF</kbd>|
|`\n`|Carriage return <kbd>CR</kbd>|