## List of all commands implemented

### Core

* 'playername' = required | [playername] = optional 

1. Join  - Join Private Channel
2. Invite - Invite [playername] | to Private Channel
3. Leave - Leave Private Channel
4. Kick - Kick [playername] | from channel
5. Kickall - Kick all users
1. cmdlist - Lists all available commands
1. addadmin - addadmin 'playerrname' | Add a new admin/promote mode
1. addmod - addadmin 'playername' | Add a new moderator
1. deladmin - deladmin 'playername' | Remove a mod or admin
1. addmember - addmember 'playernam' | Add a new member
1. delmember - delmember 'playername' [all] | Removes a member however if said member has alts registered it cannot be removed until all alts are removed first an alternative is to specify 'all' which will remove player and all hes alts.
1. register - Register to the bot
1. unregister - Unregister from bot however this command cannot be used if current character is set as main until all alts are removed.
1. online - Show all players that are on channel
1. admins - Show all admins
1. alts -
 * alts - show all your registered alts
 * alts add 'name' - Register new alt, all existing points are merged.
 * alts del 'name' - Remove character from alt list
 * alts 'playername' - Show all registered alts of 'playername'
1. lock - Lock channel, admins can still join
1. unlock - Unlocks channel
1. Shutdown - Shutdown the bot
1. whois - whois 'playername'
1. items - items 'item name'
1. quicksetup - quicksetup mode 'mode name' | Quickly change bot mode by chosing one of 4 predefined modes:  default/public/private/strict

###Raid Control
 
list - show a list of all items being rolled

add '#' - join roll for item 

rem - removes from all rolls

rem 'player name' - removes player from all rolls (Admin Only)

flatroll - Pick random winner

bid 'point amount' - Bid for item

points - Show your points

points 'player name' - Show points of player (Admin Only)

12m - List all 12 items

s7 - Loot table not added

s13 - Loot table not added

s42 - Loot table not added
 
#######raid [sub-command]
* start [description]
* stop
* pause
* resume
* lock
* unlock
* join
* leave
* kick 'player'
* add 'player'
* reward 'point amount' - all player in raid are notified with their total points after reward is applied
* deduct 'point amount' - all player in raid are notified with their total points after deduct is applied
* bid 'item/item name' - Starts auction for item
* cancelbid
* loot 'item/item name' - Adds item to flatroll list, 'clear' to clear loot list



