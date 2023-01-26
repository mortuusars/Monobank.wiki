### Monobank uses loot-tables to randomly generate lock combinations and loot.

A datapack can be created to change default loot-tables.

Initial combination loot-table (the one that is randomly set when placing a new Monobank) can be changed replacing `data/monobank/loot_tables/combination/default.json`.

Each village-type vault has its own loot-tables for monobank:
- Plains Vault: `loot_tables/combination/village/plains` for combination and `loot_tables/monobank/village/plains` for contents.
- Taiga Vault: `loot_tables/combination/village/taiga` for combination and `loot_tables/monobank/village/taiga` for contents.
and so on...

--

Defaults can be found here: 
- [Combination](https://github.com/mortuusars/Monobank/tree/master/src/generated/resources/data/monobank/loot_tables/combination)
- [Village Contents Loot Tables](https://github.com/mortuusars/Monobank/tree/master/src/generated/resources/data/monobank/loot_tables/monobank/village)