RoseChat currently has two events, with more planned in future updates.

### PreParseMessageEvent
This is called before a message is parsed. This can be used for editing the message or blocking the message before the message is sent.<br>
`event.getMessage()` returns a RoseMessage object.<br>
The RoseMessage object can be used to get the sender, `event.getMessage().getSender()`.<br>
It can also be used to get the player input, `event.getMessage().getPlayerInput()`.<br>
There is also `event.getViewer()` which returns the viewer of the message.

### PostParseMessageEvent
This is called after a message is parsed. This can be used to edit the message once more, but using Components.<br>
The methods `event.getMessage()` and `event.getViewer()` also exist here.<br>
To edit the components, you can use `event.setMessageComponent()`.
