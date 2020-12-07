> The Event function is a bit confusing to use due to lack of examples.
> I can't figure it out. 

example: 
```
"msg", "cat", "hello", "msg", ["hello kitty"]
```
which means you take a message event from a user (which id contains "cat") and the message contains "hello".
you reply the message action back ("msg") with the string "hello kitty".

```
"join", "", "", "dm", ["$user", "welcome to the room"]
```
which welcome the new user by sending a direct message "welcome to the room".
(the second empty string in config is a RegExp matches everyone, while third is RegExp matches the event content) 

If you want the restrict the user, the one matched the tripcode (`#L/CaT//Hsk`) can get the room via command `/host`

```
"msg", "#L/CaT//Hsk", "^/host", "horm", ["$user"]
```