# Built-in types

## Types list

List of all *currently known* built-in types. Many types have special properties for how data is displayed. For example, `ATEXT` and `WTEXT` can be used to display fixed-size character arrays, while `ASCII` and `UNICODE` can be used to display pointers to null-terminated cstrings.

Implicit **Ptr** types are automatically considered a pointer. Appending `*` to these type may be redundant.

The integer types `INT`, `UINT` (as well as most other types) will fill the size of their field. As such, for a `signed short` you would use `WORD INT`, and for an `unsigned long long` you would use `QWORD UINT`.

This table also acts as a list of all types supported by the `TYPE` block (with exception to `PURGE`, whose purpose is not known).

|Size   |Ptr|Type         |Notes|
|------:|:-:|:------------|:----|
|*any*  |   |`HEX`        ||
|*any*  |   |`HEXDATA`    ||
|*any*  |   |`HEX8`       ||
|*any*  |   |`BOOL`       |boolean (`FALSE`, `TRUE`)|
|*any*  |   |`BYTE`       ||
|*any*  |   |`WORD`       ||
|*any*  |   |`INT`        ||
|*any*  |   |`UINT`       ||
|*any*  |   |`VOID`       |does not require `*`|
|`DWORD`|`*`|`VOIDPTR`    ||
|*any*  |   |`CHAR`       ||
|*any*  |   |`WCHAR`      ||
|`DWORD`|`*`|`ASCII`      |ptr to cstring|
|`DWORD`|`*`|`UNICODE`    |ptr to wide cstring|
|*any*  |   |`MASCII`     ||
|*any*  |   |`MUNICODE`   ||
|`DWORD`|`*`|`FORMAT`     |[printf format][printf] cstring|
|`DWORD`|`*`|`WFORMAT`    |[printf format][printf] wide cstring|
|`DWORD`|`*`|`SCAN`       |[scanf format][scanf] cstring|
|`DWORD`|`*`|`WSCAN`      |[scanf format][scanf] wide cstring|
|*any*  |   |`ATEXT`      |array cstring|
|*any*  |   |`WTEXT`      |array wide cstring|
|*any*  |   |`RSRC_STRING`||
|*any*  |   |`QUAD`       ||
|*any*  |   |`QUAD_LO`    ||
|*any*  |   |`QUAD_HI`    ||
|`DWORD`|   |`FLOAT`      |32-bit IEEE floating point|
|`QWORD`|   |`DOUBLE`     |64-bit IEEE floating point|
|*any*  |   |`DOUBLE_LO`  ||
|*any*  |   |`DOUBLE_HI`  ||
|`TBYTE`|   |`LDOUBLE`    |80-bit IEEE floating point|
|*any*  |   |`LDOUBLE_LO` ||
|*any*  |   |`LDOUBLE_MI` ||
|*any*  |   |`LDOUBLE_HI` ||
|*any*  |   |`HANDLE`     ||
|*any*  |   |`HWND`       ||
|*any*  |   |`HMODULE`    ||
|*any*  |   |`HDC`        ||
|*any*  |   |`HGDI`       ||
|*any*  |   |`HMEM`       ||
|*any*  |   |`HKEY`       ||
|`DWORD`|`*`|`CALLBACK`   |`__stdcall` function|
|`DWORD`|`*`|`WINPROCA`   |*[WNDPROC][WNDPROC]*(?) function|
|`DWORD`|`*`|`WINPROCW`   |*[WNDPROC][WNDPROC]*(?) function|
|*any*  |   |`PROCID`     ||
|*any*  |   |`NETSW`      ||
|*any*  |   |`NETSD`      ||
|*any*  |   |`NETGW`      ||
|*any*  |   |`NETGD`      ||
|*any*  |   |`NETBW`      ||
|*any*  |   |`NETBD`      ||
|*any*  |   |`NETCI`      ||
|*any*  |   |`NETCH`      ||
|*any*  |   |`NETCF`      ||
|*any*  |   |`NETCU`      ||


## Enums list

List of all *currently known* built-in enum types.

|Type     |Notes|
|--------:|:----|
|`BOOL`   |`FALSE` for `0`, `TRUE` for everything else|
|`ERRNO`  |C error number codes|
|`HRESULT`|HRESULT error codes|
|`MESSAGE`|Windows messages (`WM_`, etc.)|

## Structures

OllyDbg contains numerous built-in structures often seen in WINAPI and C runtime, these can be viewed while debugging by opening the **Decode as structure** dialog and browsing the list of available structures. Common types that may be useful are `POINT`, `SIZE`, `RECT`, etc.

### Structure Bugs

The built-in structure `GUID` incorrectly defined, and only seems to consume 9 bytes with the following fields: `DWORD`, `WORD`, `WORD`, `BYTE`. The last field *should* be an array: `BYTE*0x8`.

The following is a redefinition that can be added to `common.arg` to correct and override usage of the structure. However note that any built-in (or already-defined) structures using `GUID` will continue to use the original structure.

```cpp
STRUCT GUID
    DWORD    UINT data1
    WORD     UINT data2
    WORD     UINT data3
    BYTE*0x8 UINT data4
END
```




<!-- ======== MARKDOWN REFERENCES ======== -->

[WNDPROC]: <https://docs.microsoft.com/en-us/windows/win32/api/winuser/nc-winuser-wndproc>
[printf]: <https://www.cplusplus.com/reference/cstdio/printf/>
[scanf]: <https://www.cplusplus.com/reference/cstdio/scanf/>
