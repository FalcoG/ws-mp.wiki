# Events
## WebSocket Server
### Connectivity

`connection` Incoming connection

`connect` Player successfully connects

`disconnect` Player disconnects from the server with a given reason

`update` Player performs an action (**beware**: can be called multiple times in a second)


### Player actions

`text` Player sends a chat message

`command` Player sends a command

`spawn` Player spawns

`death` Player dies by either suicide or another player


