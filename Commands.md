Gerald recognises commands. You can issue a command by typing into chat (or `/tell`ing the bot):
`[Gerald|Bot|<bot's username>][,|!|?] <command>`
Example:
`Gerald! Time 5s`

"Master" commands can only be performed by someone in the `masters` list of the `config.json` file, and public commands can be performed by anyone who isn't in the `scum` list of the `config.json`.

Commands:

Master

Name    | Usage        | Description
------- | ---------------- | -----------
`attack`  | \<player\>     | Attack a player, following them around. and swinging the item in hand repeatedly.
`quit`    |              | Leave the game.
`rampage` | \[\<time\>\]     | Hit everything in a roughly 5 block radius with the item in hand
`say`     | \<message...\> | Enter a message into chat

Public

Name   | Usage       | Description
------ | ----------- | -----------
`follow` | \<player\> [`in` your face] | Follow a player around; if you specify an extra argument (`in`) after the player's name, the bot will be '`in` your face'. Not being in your face is quite imperfect as of yet, so it is recommended you specify that the bot should be in the player's face.
`go`     | `to` \<player\> | Walk to a player
`show`   | `help`|`status` | Help shows all the commands, and status shows the bot's health and hunger ratings.
`stop`   |             | Stop walking, following, timing, attacking, and rampaging.
`time`   | \<time...\>   | Times are interpreted like this: `time 5u`, where `u` could be `s` for seconds, `m` for minutes, `h` for hours, or anything else for milliseconds. Don't expect the bot to stay online for hours, though...
`equip`  |               | Equip armour and a weapon from the inventory, choosing the best item for each slot.