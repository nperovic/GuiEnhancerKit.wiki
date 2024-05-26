Welcome to the GuiEnhancerKit wiki!

# OnMessage

Registers a function or method to be called whenever the [Gui](https://www.autohotkey.com/docs/alpha/lib/Gui.htm) receives the specified message.

```ahk
GuiOrCtrlObj.OnMessage(MsgNumber, Callback [, AddRemove])
```


## Parameters

### MsgNumber
> Type: [Integer](https://www.autohotkey.com/docs/alpha/Concepts.htm#numbers)  

The number of the message to monitor.

### Callback
> Type: [String](https://www.autohotkey.com/docs/alpha/Concepts.htm#strings) or [Function Object](https://www.autohotkey.com/docs/alpha/misc/Functor.htm)  

The function, method or object to call when the message is received.

If the GUI has an event sink (that is, if [Gui()](https://www.autohotkey.com/docs/alpha/lib/Gui.htm#Call)'s *EventObj* parameter was specified), this parameter may be the name of a method belonging to the event sink.

Otherwise, this parameter must be a [function object](https://www.autohotkey.com/docs/alpha/misc/Functor.htm).
### AddRemove
> Type: [Integer](https://www.autohotkey.com/docs/alpha/Concepts.htm#numbers)  

If omitted, it defaults to 1 (call the callback after any previously registered callbacks). Otherwise, specify one of the following numbers:

- 1 = Call the callback after any previously registered callbacks.
- -1 = Call the callback before any previously registered callbacks.
- 0 = Do not call the callback.


## Callback Parameters

The callback receives up to four parameters:

    Callback(GuiOrCtrlObj, wParam, lParam, MsgNumber)

However, refer to the [notes for OnEvent](https://www.autohotkey.com/docs/alpha/lib/GuiOnEvent.htm#Callback_Parameters), especially regarding `this` and the *GuiOrCtrlObj* parameter.


## Callback Return Value

If the callback returns a non-empty value, it is used as the message's reply, any remaining callbacks are not called, and the Gui window's default processing of the message is suppressed.

The callback should return either an Integer or an empty string, or not explicitly return.


## Remarks

These notes for [OnEvent](https://www.autohotkey.com/docs/alpha/lib/GuiOnEvent.htm) also apply to OnMessage: [Threads](https://www.autohotkey.com/docs/alpha/lib/GuiOnEvent.htm#Threads), [Destroying the GUI](https://www.autohotkey.com/docs/alpha/lib/GuiOnEvent.htm#Destroying_the_GUI).

When the callback is called, A\_EventInfo and the last found window are set as per [Additional Information Available to the Callback](https://www.autohotkey.com/docs/alpha/lib/OnMessage.htm#Additional_Information_Available_to_the_Callback).

Gui-specific message callbacks are called after global message callbacks (registered with the [OnMessage](https://www.autohotkey.com/docs/alpha/lib/OnMessage.htm) function), but before the Gui window's own default processing takes place.

The callback function may be called recursively if the message is received while the callback is already running. The number of threads that can be started is limited only by [#MaxThreads](https://www.autohotkey.com/docs/alpha/lib/_MaxThreads.htm).

If *GuiOrCtrlObj* is a control, window subclassing is used to detect or intercept messages sent directly to the control. These messages are not detected by the global [OnMessage](https://www.autohotkey.com/docs/alpha/lib/OnMessage.htm) function.


## Related

[Gui](https://www.autohotkey.com/docs/alpha/lib/Gui.htm) and [GuiControl](https://www.autohotkey.com/docs/alpha/lib/GuiControl.htm) methods: [OnEvent](https://www.autohotkey.com/docs/alpha/lib/GuiOnEvent.htm), [OnNotify](https://www.autohotkey.com/docs/alpha/lib/GuiOnNotify.htm), [OnCommand](https://www.autohotkey.com/docs/alpha/lib/GuiOnCommand.htm)

Functions: [OnMessage](https://www.autohotkey.com/docs/alpha/lib/OnMessage.htm), [PostMessage](https://www.autohotkey.com/docs/alpha/lib/PostMessage.htm), [SendMessage](https://www.autohotkey.com/docs/alpha/lib/SendMessage.htm), [Critical](https://www.autohotkey.com/docs/alpha/lib/Critical.htm), [DllCall](https://www.autohotkey.com/docs/alpha/lib/DllCall.htm)

Other: [List of Windows Messages](https://www.autohotkey.com/docs/alpha/misc/SendMessageList.htm), [Threads](https://www.autohotkey.com/docs/alpha/misc/Threads.htm)