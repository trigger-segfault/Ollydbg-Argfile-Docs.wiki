# CONST statement

Define a constant **unsigned integer** value.

Constants can be used in-place where any number would normally be required in an `.arg` file (wherever an error message states it *"expects a constant"*), the only exception to this being *defining other constants*.

## Usage
```cmd
CONST <number> <name>
```

## Example
Remember that all numbers are defined in hexadecimal.

```cmd
CONST 0xa MYCONST_TEN
CONST 10 MYCONST_SIXTEEN
```
