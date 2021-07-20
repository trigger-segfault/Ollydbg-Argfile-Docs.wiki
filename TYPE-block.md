# TYPE block

This monolithic block of possibilities does **A LOT** of things, and almost none of them make sense at the moment. The only known usage is that they are ***required*** to use `GROUP` as a type in `STRUCT` declarations.

## Usage
```cmd
TYPE <name>  [[body...]]  END
    GROUP:   GROUP <identifier:group>
    STRUCT:  STRUCT <identifier:struct>
    IF:      IF [op] <number>  [[body...]]  ENDIF
      OP:    <EQ|NE|SET|BIT|ZERO|CLR|LE|GE|<MASK|FIELD> <EQ|NE>>
        BODY:  **everything from TYPE body except SELECT block, IF can be nested**
        ELIF:  <ELIF|ELSEIF> [op] <number>  [[body...]]
        ELSE:  ELSE  [[body...]]
    SELECT:  SELECT <MASK|FIELD|SIGFIELD> <number>  [[body...]]  ENDSEL
        BODY:  **everything from TYPE body except SELECT|IF block**
    SET:     SET <name> [OUT] <name2[*]>   **BUG: "SET <name> <name2[*]> <blah>" is valid??**
    BIT:     BIT <number> <name>
    HEXBITS: HEXBITS <number>
    TEXT:    TEXT <textdata>
    TEXT:    TEXT <"text data">
    PURGE:   PURGE   **NOTE: functionality unknown, may just be another type**
    TYPE:    <HEX|HEXDATA|HEX8|BOOL|BYTE|WORD|INT|UINT|VOID|VOIDPTR|CHAR|WCHAR|
              ASCII|UNICODE|MASCII|MUNICODE|FORMAT|WFORMAT|SCAN|WSCAN|ATEXT|WTEXT|
              RSRC_STRING|QUAD|QUAD_LO|QUAD_HI|FLOAT|DOUBLE|DOUBLE_LO|DOUBLE_HI|
              LDOUBLE|LDOUBLE_LO|LDOUBLE_MI|LDOUBLE_HI|HANDLE|HWND|HMODULE|HDC|
              HGDI|HMEM|HKEY|CALLBACK|WINPROCA|WINPROCW|PROCID|NETSW|NETSD|NETGW|
              NETGD|NETBW|NETBD|NETCI|NETCH|NETCF|NETCU>
```

## Example

No examples are currently given (aside from [[GROUP type declarations|GROUP-block#example]]) as the functionality of `TYPE` is barely understood.