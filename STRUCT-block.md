# STRUCT block

Define a data structure. In the memory view in OllyDbg, data and pointers to data can be decoded as structures (or an array of **N** structures).

## Usage
```cmd
STRUCT <name>  [[<body>...]]  END
    FIELD: <fieldsize>[*<repeat>] <type>[*] <name>
      FIELDSIZE: <BYTE|WORD|THREE|DWORD|QWORD|TBYTE>  **SIZES: 1,2,3,4,8,10**
```

### Fieldsize

Fieldsize ***cannot*** be substituted with any other keywords or plain numbers. The only way to increase the size of a field is through the **repeat** option.

|Field  |Bytes|
|------:|:----|
|`BYTE` |1    |
|`WORD` |2    |
|`THREE`|3    |
|`DWORD`|4    |
|`QWORD`|8    |
|`TBYTE`|10   |

### Repeat

The **\*&lt;repeat&gt;** part of the **fieldsize** will optionally define how many times to repeat the field. The behavior of this is a bit awkward, as it depends on the **type** being assigned to the field.

#### Standard repeats
The repeat count just acts a fixed array of **repeat** size. Each array item is displayed on a separate line when decoding a structure in OllyDbg, making it very impractical for navigating large sets of data.

#### Structure repeats
A multiple of bytes equal to the size of the structure must be defined. For this, it is often easiest to use `BYTE*0x<size>`, as it offers the most precision, and the actual **fieldsize** does not matter.

#### Pointer repeats
A `DWORD` must be used to match the size of a pointer. Repeats behave as a normal array.

#### Float repeats
A `DWORD`, `QWORD`, or `TBYTE` must be used for their respective float types: `FLOAT`, `DOUBLE`, `LDOUBLE` (not including the `_LO`, `_MI`, `_HI` types). Repeats behave as a normal array.

#### Text repeats
The repeat count defines the length of a character array for `ATEXT` and `WTEXT`. Not only is this extremely useful for fixed-size null-terminated strings. But it's the **best option** for compacting large quantities of data that are either unimportant, or would otherwise cause endless scrolling to reach beyond the field.

### Issues

The **fieldsize** is ***not fully guaranteed*** to consume the exact amount of data. For example, try creating a structure with: `BYTE*0x10 GUID guid`, you'll see that only 9 bytes are consumed... but this is likely a specific bug with OllyDbg's built-in `GUID` struct.

Nesting a self-referencing struct pointer isn't really possible, not to mention that pointers to structures within structures are basically useless in OllyDbg. The decoded structure view do not allow copying or navigating to a pointer address, like you can normally do in the memory view. If you want to include a *"fake"* `STRUCT` referencing itself, define a dummy `STRUCT` of the same name beforehand (fields don't matter). Note that the redefined structures will not retroactively apply to other structures, meaning the nested pointer will still point to the dummy structure type (*but again*, struct pointers are not helpful to begin with).

## Example
```cmd
STRUCT MyStruct
    DWORD UINT foo      // unsigned int
    BYTE  UINT bar      // unsigned char
    DWORD ASCII* lpText // points to a null-terminated cstring (the '*' is probably redundant)
    BYTE*0x100 ATEXT displayName // flat character array: char[256]
                                 // ATEXT generally seems like the best choice
                                 // for a type to consume a lot of bytes that
                                 // are unknown/or unused.
    QWORD*2 RECT rcClient  // WINAPI RECT structure: { left, top, right, bottom }

    BYTE*10 INT sixteenBytes  // Be careful, ALL numbers are read in hexadecimal,
                              // it's recommended to ALWAYS include the hex specifier: 0x10
END
```
