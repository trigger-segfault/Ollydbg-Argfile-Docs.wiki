# RAWDATA block

Define raw binary data. `FEATURES` may be similar to what is defined in a PE executable's section flags... but I more research needs to be put in to confirm this.

## Usage
```cmd
RAWDATA <name>  [[<body>...]]  END
    BYTES:    [BYTE] <number[ number[ number [...]]]>
    DWORDS:   DWORD  <number[ number[ number [...]]]>
    TEXT:     <"ascii text data">
    FEATURES: FEATURES <number>  **ONCE: | OPTIONAL:**
```



## Example
```cmd
RAWDATA MyRawdata
    0xff 11 0xad 4 1   // implicit BYTE values
    BYTE 0xff 11 0xee  // explicit BYTE values
    // hex bytes require spacing, this would be invalid:
    // BYTE 0x11ff4448762429837456892374562398746
    DWORD 0xff 11 0xee       // DWORD values
    DWORD 123123 MYCONST_TEN // DWORD values with constant identifier
    "HELLO WORLD"      // ASCII text data

    FEATURES 0x25253453      // feature flags(?)
END
```