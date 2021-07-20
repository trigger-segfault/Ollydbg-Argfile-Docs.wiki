# GROUP block

Define an enumeration. It's not clear if flags are supported.

All constants defined within a `GROUP` block are **global**, just as if they were defined outside of a `GROUP block` (and like C enums).

## Usage
```cmd
GROUP <name>  [[body...]]  END
    CONST: CONST <number> <name>
```

### Issues

The counter displaying the number of groups loaded in the log does not work, however groups still function "normally".

***There is a very limited number of groups allowed to be defined***, as they are stored in a fixed-size array that is believed to be 24 in size. Worse still, some groups already seemed to be defined before-hand. It's best to use groups sparingly for when seeing an enumeration display is essential or helpful.

## Example
In order to use a `GROUP` in a `STRUCT` declaration, the group must be declared within a `TYPE` block.

```cmd
GROUP MyGroup
    CONST 0x0 MYGROUP_0
    CONST 0x1 MYGROUP_1
    CONST 0x2 MYGROUP_2
END
// The name conflicts here are not an issue. However, they don't need to be the same.
//  (the name of TYPE must be used by STRUCT)
TYPE MyGroup  GROUP MyGroup  END

STRUCT UsesMyGroup
    DWORD MyGroup mygroup  // displays values (0, 1, and 2) as group names.
END
```