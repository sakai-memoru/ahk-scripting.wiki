# Hello, world!!

```ahk
#Requires AutoHotkey v2.0

;;; global variables
Console := FileOpen("*", "w")

;;;
;;; GetMessage
;;; @param {string} name
;;; @return {string} message
;;;
GetMessage(name){
;;;
message := "Hello, " name "!!"
;
return message
}

Main(){
;;; Main function
msg := GetMessage("AHK")
Console.WriteLine(msg)

}

;;; entry point
Main()

```

