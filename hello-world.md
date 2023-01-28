## the script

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

::/run main:: {
; hotstrings = /run main
Main
}

```

## reference
### comment
- https://www.autohotkey.com/docs/v2/Language.htm#comments

```
Run "Notepad" ; This is a comment on the same line as a function call.
```

### hotkeys
- https://www.autohotkey.com/docs/v2/Hotkeys.htm

|symbol|description|
|------|-----------|
| `#`  |Win key|
| `!`  |alt key|
| `^`  |ctrl key|
| `+`  |shift key|

