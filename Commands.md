* <a href = "#help">help</a>
* <a href = "#claim">claim</a>
* <a href = "#unclaim">unclaim</a>
* <a href = "#adminclaim">adminclaim</a>
* <a href = "#removeadminclaim">removeadminclaim</a>
* <a href = "#removeclaim">removeclaim</a>
* <a href = "#trust">trust</a>
* <a href = "#untrust">untrust</a>
* <a href = "#addfriend">addfriend</a>
* <a href = "#acceptrequest">acceptrequest</a>
* <a href = "#addinteractable">addinteractable</a>
* <a href = "#removeinteractable">removeinteractable</a>
* <a href = "#listinteractables">listinteractables</a>
* <a href = "#reload">reload</a>

<code>/landprotect</code> - Base command for all subcommands and tells the user the author and version of this plugin. Also tells the player the help command that shows all other commands.  
Aliases: /landprotect, /lp  
Permission: none.

***

<a name = "help"><code>/lp help</code></a> - shows all commands, their usage, aliases, description, permission, and whether or not the player has access to that command.
Aliases: /lp help  
Permission: landprotect.help.command

***

<a name = "claim"><code>/lp claim</code></a> - claims the current chunk the player is standing in if not claimed and hasn't reached the claim limit. 
Aliases: /lp claim  
Permission: landprotect.claim.command

***

<a name = "unclaim"><code>/lp unclaim</code></a> - unclaims the current chunk the player is standing in if claimed and removes all trusts added to it.
Aliases: /lp unclaim  
Permission: landprotect.unclaim.command

***

<a name = "adminclaim"><code>/lp adminclaim</code></a> - claims the current chunk the player is standing in as an adminclaim if not claimed.
Aliases: /lp adminclaim  
Permission: landprotect.adminclaim.command

***

<a name = "removeadminclaim"><code>/lp removeadminclaim</code></a> - removes the current chunk the player is standing in from being an adminclaim.  
Aliases: /lp removeadminclaim  
Permission: landprotect.removeadminclaim.command

***

<a name = "removeclaim"><code>/lp removeclaim</code></a> - forcefully removes the current chunk the player is standing in from being claimed. Only works on player claims. 
Aliases: /lp removeclaim  
Permission: landprotect.removeclaim.command

***

<a name = "trust"><code>/lp trust \<player></code></a> - gives the target player access to the current claim the player that executed the command is standing in if owned by that player.

***

<a name = "untrust"><code>/lp untrust \<player></code></a> - same as trust but revokes access to the claim the player is standing in.

***

<a name = "addfriend"><code>/lp addfriend \<player></code></a> - sends a friend request to the target player if they have no current requests. The player will have 60 seconds to accept.

***

<a name = "acceptrequest"><code>/lp acceptrequest</code></a> - accepts the current friend request.

***

<a name = "addinteractable"><code>/lp addinteractable [\<block-id>]</code></a> - If a proper block-id argument is entered it will add the block-id as interactable in adminclaims. if no argument is entered then the next block the player right clicks after executed this command will be added as interactable.

***

<a name = "removeinteractable"><code>/lp removeinteractable [\<block-id>]</code></a> - similar to addinteractable but removes the block id specified if a proper block-id is entered. If no argument is entered then the next block the player right clicks will be removed if currently added as interactable.

***

<a name = "listinteractables"><code>/lp listinteractables</code></a> - lists the block-ids of all current blocks interactable in adminclaims

***

<a name = "reload"><code>/lp reload</code></a> - reloads the config

***