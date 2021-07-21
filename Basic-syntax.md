# Basic syntax

## Case sensitivity

Keywords, fieldsizes, and other hardcoded terms are **case-insensitive**. Though the standard used within OllyDbg is **UPPERCASE** for all hardcoded keywords (and underscores only with a small selection of `TYPE` block *"keyword"* types: `RSRC_STRING`, `*_LO`, `*_HI`, *etc.*).

The confusing aspect of this is how `TYPE` block keywords (which include most *if not all* of the built-in types) ignore casing, while `STRUCT` block fields **require** exact case for a field's type (even the built-in types).

Everything else (pretty much just identifiers) is considered **case-sensitive**. As usually the case with type declarations in programming.

<!--
Everything is **case sensitive**. This means **KEYWORDS**, type names, *everything* requires exact casing. All keywords and built-in types use **UPPERCASE** (without `_`'s). But casing is purely user-choice for user-defined types and populated built-in WINAPI structures.
-->

***

## Literals and identifiers

### Numbers

Unsigned integers only. If you need a negative number (such as `-1`), you must write it in hex (`0xffffffff` for two's compliment of `-1`).

First of all... ***everything is in hex by default!*** Don't be fooled by the hex specifier *not being required*, it can very easily come to bite you later if you're not paying attention. Note however, that **you can write numbers in decimal notation** using the `.` postfix. See the **Notation specifiers** table below for examples.

```cmd
CONST 10   MYCONST_10   // this evaluates to 16 (0x10)
CONST 0x10 MYCONST_0x10 // this evaluates to 16 (0x10)
CONST 0xa  MYCONST_0xa  // this evaluates to 10 (0xa)
CONST a    MYCONST_a    // this produces an ERROR because first alpha characters
                        //  are not treated as a number without a hex specifier!
CONST 1a   MYCONST_1a   // this evaluates to 26 (0x1a)
                        //  on the other hand, alpha hex characters **CAN** appear
                        //  when a number starts with a digit character.
CONST 10.  MYCONST_10d  // this evaluates to 10 (0xa), the '.' suffix is a decimal specifier
```

<!--Nevermind... octal doesn't work
CONST 010  MYCONST_010  // this evaluates to 8 (0o10), octal is loosely parsed when all digits are 0-7
CONST 019  MYCONST_019  // this evaluates to 25 (0x19), '0' prefix will not trigger octal with out-of-range chars
-->

#### Notation specifiers

|Specifier |Type|Example|Usage|
|:--------:|:-|:-|:-|
|*none*    |-     |`6a`, `10`|Implicit hexadecimal notation (must start with a digit).|
|`0`       |Prefix|`0dead`   |Hacky hexadecimal notation (not a *real* specifier, but prepending `0` ensures a number with alpha characters will be parsed correctly *without* changing the value).|
|`0x`, `0X`|Prefix|`0xbeaf`  |Prefix hexadecimal notation (required for numbers starting with alpha characters).|
|`h`, `H`  |Suffix|`1ffh`    |Suffix hexadecimal notation (this ***still fails*** to parse numbers starting with alpha characters).
|`.`       |Suffix|`113.`    |Decimal (base 10) notation (the only way to write out unsigned decimal integers).|
|`'_'`     |Quoted|`'A'`     |Character notation (evaluates to ASCII character code).|

**Octal:** It seem like octal was intended to be loosely supported when parsing numbers, but the comparison to handle this checks for decimal by `char <= '9'`, rather than `char > '7'`.

**Floats:** The script parser supports floating point numbers (*by using a `.` prefix it seems?*), but there has yet to be a known scenario where an `.arg` file willingly accepts this token type.


<!--|`0`       |Prefix|`010`     |Loose octal notation (only acts as octal if no characters in ranges `8-9` or `a-f` are encountered).|-->


### Strings

String literals are defined by surrounding text with `"double quotes"`. Strings have some varied uses, and in some cases they are *required* to perform certain actions.

The `INFO` statement requires a quoted string for its message.


#### Characters

Character literals (`'A'`) are also supported in some (*if not all*) instances where a number is requested. They allow for the same escapes as shown below.



#### String character escapes

The following character escapes are supported, however any control characters *(including tab)* may not display correctly in the log or other outputs. Other escapes (such as all C escapes) may be supported, but they have not been properly checked yet.

|Escape|Character|
|:-----|:--------|
|``\\``|Backslash ``\``|
|`\"`  |Double-quote `"`|
|`\'`  |Single-quote `"`|
|`\0`  |Null character <kbd>NUL</kbd>|
|`\n`  |New line <kbd>LF</kbd>|
|`\r`  |Carriage return <kbd>CR</kbd>|


### Identifiers

Identifier names allow *at least* the standard selection of characters used by most programming languages:

* Starts with: `A-Z`, `a-z`, `_`
* Can then contain: `0-9`, `A-Z`, `a-z`, `_`

Identifier names can be defined in quotes (even with spaces), and most of the time can be referenced in the same fashion. `STRUCT` block repeat count constants are the only known scenario where quoted identifier names will not work.

```cmd
STRUCT "My Struct"
    DWORD "UINT"  "my Name"
END

TYPE MyType
    "For some reason, the TYPE block allows quoted strings all over the place..."
END
```

Some other characters have been successfully parsed within an identifier, but have not been written down and analyzed yet.

Another interesting example is an error message for `CONST` statements, stating invalid usage of the `|` character:
```diff
-    Constant ends with vertical line
````


***

## Whitespace

### Comments

`//` line comments, and `/*`,`*/` block comments are supported.

The classic continuation character ``\`` (often used in languages to continue a single statement onto the next line), is **not** supported in OllyDbg `.arg files`. Neither in comments, nor in normal lines/statements.

As an example, placing the following in an `.arg` file will still display the `INFO` print output upon loading:
```cmd
// Line comment with continuation escape \
INFO "This message shows up in the log, meaning line comment continuation escapes are not supported"
```

Block comments `/* like this */` are supported as normal.


### Newlines

Line separation is required for many statements, but not all.

`"quoted strings"` **cannot** be span over multiple lines, and don't always support newline escapes (at least not as one would expect in the `INFO` print statement).

Many keyword statements do not support being placed over multiple lines, but it's hard to pinpoint which ones. Usually reported errors can help determine *when* and *when not* to add a new line when getting the message: *"expected a keywords"*... It's messy.


### Spacing

Whitespace is generally always valid between tokens, and can can be repeated as desired. Both spaces `` ``, and tabs ``\t`` are supported.

Line identation is not required, and is completely optional.

Whitespace is not required between `type*name` pointer field declarations in `STRUCT` blocks (and possibly in some other instances), though it's not very readable.

Whitespace **cannot** be used between registers in the `PRESERVES` statement of the `FUNCTION` block.

***

## Statements and blocks

Keywords that can be used at the root level (when not in a block created by any of *these same statements*).

|Statement|Usage|
|:--------|:----|
|[[INFO statement]]|A print/trace that outputs to the log window as the file is parsed.|
|[[CONST statement]]|Define a constant identifier that can be used in-place of numbers.|
|[[GROUP block]]|Define a group (enumeration), which is a collection of `CONST` definitions.|
|[[STRUCT block]]|Define a structure which can be decoded and viewed in OllyDbg.|
|[[FUNCTION block]]|Define a function typedef, with extra attributes about its behavior, and the module name that most likely describes where the function is found.|
|[[TYPE block]]|Acts somewhat like a typedef, how to make use of this is *mostly* unknown.|
|[[RAWDATA block]]|Define raw binary data, with some attributes that seem similar to PE executable sections.|
|[[TRANSLATOR block]]|Define some form of input/output text translation, how to use this is **entirely** unknown.|