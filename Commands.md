* <a href = "#removeclaim">removeclaim</a>

/landprotect - Base command for all subcommands and tells the user the author and version of this plugin. Also tells the player the help command that shows all other commands.  
Aliases: /landprotect, /lp  
Permission: none.

***

/lp help - shows all commands, their usage, aliases, description, permission, and whether or not the player has access to that command.
Aliases: /lp help  
Permission: landprotect.help.command

***

/lp claim - claims the current chunk the player is standing in if not claimed and hasn't reached the claim limit.  
Aliases: /lp claim  
Permission: landprotect.claim.command

***

/lp unclaim - unclaims the current chunk the player is standing in if claimed and removes all trusts added to it.  
Aliases: /lp unclaim  
Permission: landprotect.unclaim.command

***

/lp adminclaim - claims the current chunk the player is standing in as an adminclaim if not claimed.  
Aliases: /lp adminclaim  
Permission: landprotect.adminclaim.command

***

/lp removeadminclaim - removes the current chunk the player is standing in from being an adminclaim.  
Aliases: /lp removeadminclaim  
Permission: landprotect.removeadminclaim.command

***

<a name = "removeclaim">/lp removeclaim - forcefully removes the current chunk the player is standing in from being claimed. Only works on player claims.</a>  
Aliases: /lp removeclaim  
Permission: landprotect.removeclaim.command

***
