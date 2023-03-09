# AutoHotKey Scripting

## overview
- 

## reference
- AutoHotKey Documentation
  + https://www.autohotkey.com/docs/v2/

## dump
- [[dump wiki]]
  

## List of keys
- [List of Keys (Keyboard, Mouse and Joystick) | AutoHotkey v2](https://www.autohotkey.com/docs/v2/KeyList.htm)
	- https://www.autohotkey.com/docs/v2/KeyList.htm

[[General Keys]]





## scripting

### [[Hello-world]]

### [[hello-world-hotstrings]]


### expressions (...)
- https://www.autohotkey.com/docs/v2/Variables.htm#Expressions
- Expressions are used to perform one or more operations upon a series of variables, literal strings, and/or literal numbers.

```ahk
if (CurrentSetting > 100 or FoundColor != "Blue")
    MsgBox "The setting is too high or the wrong color is present."
```

### block {...}
- https://www.autohotkey.com/docs/v2/lib/Block.htm
- A block is used to bind two or more statements together. It can be used to change which `If` statement and `Else` statement belongs to. Although blocks can be used anywhere, currently are only meaningful when used with function definitions, If, Else, Loop statements, Try, Catch or Finally.

```ahk
{
    Statements
}
```


### [[Variables]]

### [[Functions]]