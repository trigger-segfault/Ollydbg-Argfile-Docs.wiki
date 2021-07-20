# TRANSLATOR block

This is probably supposed to replace translatable text... either in the OllyDbg interface, or in strings within the program memory dump... however, how to use these is unknown.

## Usage
```cmd
TRANSLATOR <name>  [[<body>...]]  END
    RECORD: <inputname> = <outputname>
    RECORD: <"input name"> = <"output name">
```


## Example
```cmd
TRANSLATOR MyTranslator
    "Some text" = "Some text to replace with"
    "More given text" = "dQw4w9WgXcQ"
END
```

