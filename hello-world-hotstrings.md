## simple code

```ahk
::/hello:: {
; hotstrings = /hello
Send "Hello, world{!}{!}"
}
```

- On Notepad editor, type `/hello` and space then hotstrings are replaced into "Hello, world!!".

[![Image from Gyazo](https://i.gyazo.com/b182c01ecb02d4b7a43382bfcd7a7cb2.png)](https://gyazo.com/b182c01ecb02d4b7a43382bfcd7a7cb2)

![replaced](https://i.gyazo.com/d169e946bbc06bf0b4b1cef471562d8e.png)

## sample script

```autohotkey
;;; global variables
debug_mode := true
; debug_mode := false

;;; debug method
WriteLine(val){
; debug method
if debug_mode
{
  dtm_str := FormatTime(, "yy-MM-dd HH:mm:ss")
  send dtm_str " > " val "{Enter}"
}
; end_func
return
}

;;; Main
Main() {
; main process
WriteLine("// ---------- // start")
name := "AutoHotKey"
WriteLine("Hello, " name "{!}{!}")
WriteLine("// ---------- // end..")
; end_func
return
}

;;; entry point
^+m:: {
; hotkey = ctrl+shift+m
Main
}

::/run:: {
; hotstrings = /run
Main
}

```

## reference
### comment
- https://www.autohotkey.com/docs/v2/Language.htm#comments

```ahk
Run "Notepad" ; This is a comment on the same line as a function call.
```

### hotkeys label
- Hotkeys are sometimes referred to as shortcut keys because of their ability to easily trigger an action such as keyboard macro.

```ahk
^+m:: {
; hotkey = ctrl+shift+m
Main
}
```
- https://www.autohotkey.com/docs/v2/Hotkeys.htm

|symbol|description|
|------|-----------|
| `#`  |Win key|
| `!`  |alt key|
| `^`  |ctrl key|
| `+`  |shift key|

### hotstrings label

- Although hotstrings are mainly used to expand abbreviations as you type them (auto-replace), they can also be used to launch any scripted actions.
```ahk
::/run:: {
; hotstrings = /run
Main
}

```
- https://www.autohotkey.com/docs/v2/Hotstrings.htm

## functions
- A function is reusable block of code that can be executed by calling it. 

```ahk
;;; Main
Main() {
; main process
WriteLine("// ---------- // start")
name := "AutoHotKey"
WriteLine("Hello, " name "{!}{!}")
WriteLine("// ---------- // end..")
; end_func
return
}
```
- https://www.autohotkey.com/docs/v2/Functions.htm

[[functions]]

## Built-in Function

- Send
  + https://www.autohotkey.com/docs/v2/lib/Send.htm
- FormatTime
  + https://www.autohotkey.com/docs/v2/lib/FormatTime.htm

[EOF]