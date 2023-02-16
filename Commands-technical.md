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

* Force evolving: `/witherstormmod consumedEntities set @e[type=witherstormmod:wither_storm,limit=1] 9999999`