_Important arguments:_
> `<phase_number>` A whole number between and including 0-7
> `@e[type=witherstormmod:wither_storm,limit=1]` Entity argument to target the Wither Storm

**Summoning:**

* You can summon the Wither Storm using the normal wither summoning structure (4 soul sand, 3 wither skulls), with only the center soul sand exchanged with a command block. You can get command blocks via `/give @s minecraft:command_block`

* Specific phase: `/summon witherstormmod:wither_storm ~ ~ ~ {Phase:<phase_number>}` (Replace <phase_number> with a whole number from and including 0-7)

* Phase 5.5: `/summon witherstormmod:wither_storm ~ ~ ~ {Phase:5,ConsumedEntities:300000}`

* Phase 7.5 (mass hole): `/summon witherstormmod:wither_storm ~ ~ ~ {Phase:7,ConsumedEntities:3000000}`

**Phase changing:**

* Set phase: `/witherstormmod phase set @e[type=witherstormmod:wither_storm,limit=1] <phase_number>`

* Phase 5.5: Use `/witherstormmod phase set @e[type=witherstormmod:wither_storm,limit=1] 5` then `/witherstormmod consumedEntities set @e[type=witherstormmod:wither_storm,limit=1] 300000`

* Phase 7.5 (mass hole): `/witherstormmod phase set @e[type=witherstormmod:wither_storm,limit=1] 7` then `/witherstormmod consumedEntities set @e[type=witherstormmod:wither_storm,limit=1] 3000000`

* Force evolve: `/witherstormmod consumedEntities set @e[type=witherstormmod:wither_storm,limit=1] 999999999`

**Util:**

* Entering the bowels: `/witherstormmod bowels @s @e[type=witherstormmod:wither_storm,limit=1]`

**Ultimate Targeting Types**

Ultimate targeting types changes the way the Wither Storm will choose it's player to track and follow. This feature is designed for multiplayer, and the different targeting types don't do anything with only a single player playing. To change the targeting type, go to the server config and change it to one of these values:
 
**NEAREST:** Default behavior. The Wither Storm will target the nearest player.

**FARTHEST:** The Wither Storm will track the farthest player.

**GROUP:** The Wither Storm will target the biggest group of players.

**NONE:** The Wither Storm won't target anybody and will just stay still

Along with this, you can give a player or yourself the amulet, which will override the ultimate targeting type (toggleable in the server config). The nearest player with an amulet will be targeted by the Wither Storm. 

You can further override the targeting type by specifying a specific player for the Wither Storm to target, overriding the amulet as well. Use `/witherstormmod ultimateTarget set @e[type=witherstormmod:wither_storm,limit=1] <player>` to set it, and `/witherstormmod ultimateTarget clear @e[type=witherstormmod:wither_storm,limit=1]` to clear the override