To create a Monobank with custom combinations, loot-tables etc. for use in structures / maps / quest rewards you can use /give command.

The procedure is similar to vanilla chests:

Start by defining BlockEntityTag:
`/give @s monobank:monobank{BlockEntityTag:{}}`

Then you have several parameters to customize:

_All parameters are optional. Parameters should be separated by a comma._ 

- ### `LootTable`: 
   - Inventory loot table. Same as in vanilla chests.
   - `LootTableSeed` can also be specified.

_**LootTable will be instantly unpacked if Monobank is unlocked (when placed).**_

_Example: `LootTable:"monobank:monobank/village/taiga"`_

- ### `Owner`
  - `Type`: type of the owner. Can be set to `"player"` or `"npc"`. 
  - `UUID`: id of the player. Only used when type is set to `"player"`.

Usually you'd only use it when setting type to `"npc"`. Otherwise it's better to skip `Owner` parameter completely as it will be set anyway to the player that places the bank.

_Example: `Owner:{Type:"npc"}`_

- ### `Lock`
  - `Locked`: whether monobank is locked or unlocked. `1b` or `0b` respectively.
  - `CombinationTable`: path to combination loot-table. _Example: `"monobank:combination/village/taiga"`_
  - `Combination`: Combination that is used to unlock the bank. Sequence of 3 items. `CombinationTable` will take priority when both is set. _Example: `["minecraft:apple", "minecraft:chain", "minecraft:bottle"]`_.

_Example: `Lock:{Locked:1b,CombinationTable:"monobank:combination/village/taiga"}`_

-- 

Full command example:

`/give @s monobank:monobank{BlockEntityTag:{LootTable:"monobank:monobank/village/taiga",Owner:{Type:"npc"},Lock:{Locked:1b,CombinationTable:"monobank:combination/village/taiga"}}}`




