# FUNCTION block

Defines a function. A function must either specify a module it comes from, or `_INTERN_`, which supposedly means the current module.

## Usage
```cmd
[NORETURN] <convention> <module|_INTERN_>.<name>  [[body...]]  END
  CONVENTION: <FUNCTION|PASCAL|CFUNC|STDFUNC|STDC>
    ARGS:       [OUT|MARK] <type> <name>  **OUT: requires type to be pointer, MARK: usage unknown**
    VARARGS:    ...
    RETURNS:    RETURNS <type>  **ONCE: | OPTIONAL:**
    PRESERVES:  PRESERVES <REG[,REG[,REG[,...]]]>  **ONCE: | OPTIONAL: | BUG: requires empty line afterwards**
```

### NORETURN

It's unclear whether the `NORETURN` keyword states the function has no return value (`void`), or if it does not *return to the caller at all* (aka exits).

### PRESERVES

States what registers are left untouched (or restored) after the function call has returned. It seems this only supports the 8 **Exx** registers (and not other registers such as **STx**. This *does not* allow listing of smaller parts of individual registers (I.E. `AX`,`AL` cannot be used in-place of `EAX`).

|`EAX`|`EBX`|`ECX`|`EDX`|`EDI`|`ESI`|`EBP`|`ESP`|
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|

### Issues

For some reason, `PRESERVES` requires an empty line after it, otherwise we get the error:
```diff
-    Line <__LINE__+1>. Extra characters on line
```
It's possible `PRESERVES` expects its register parameters to be defined on another (or individual lines), but it's not clear.


## Example
```cmd
FUNCTION MyModule.MyFunction
    // parameteres
    OUT BYTE* lpBuffer
    UINT count
    // return value
    RETURNS UINT
    // information for disassembler
    PRESERVES EAX,ECX,EDI  // Note how we require the empty line after preserves... :\

END
```