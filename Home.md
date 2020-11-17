Welcome to the My-TTGO-Watch-MyBasic wiki!

The basic interpreter is based on https://github.com/paladin-t/my_basic so refer to it's wiki for the language reference.

currently the language extension includes the following categories and functions:

** Generic Hardware
* analogRead(port)
* pinMode
* digitalWrite
* analogWrite
* millis
* DELAY
* peek
* poke
* peekas
* pokeas
* malloc
* sersend

** TTWatch specific
* GetTime
* GetBatteryPct
* Motor

** File I/O
* FOPEN
* FCLOSE
* FPEEK
* FPOKE
* FREAD
* FREAD_LINE
* FWRITE
* FWRITE_LINE

** LvGL user interface
* GetMainLvObj()
* LvButtonCreate(ParentLv,x,y,w,h)
* LvLabelCreate(ParentLv,x,y,w,h)
* LvLabelSetText(LvObj,"Text")
* SetLvEventHandler(LvObj,"HandlerFunction")
* LvMsgbox("Option1","Option2","Etc","")
