#### You can create advancement that checks for the amount of specific item in a Monobank. 

This can be useful for modpack developers to basically check how many items player has aquired. I'd even say this feature alone can be a reason for a mod to be created. 
###### _This was the reason this mod was created. If you haven't figured out by now :)_

---

So, the advancement itself is similar to the vanilla `inventory_changed` advancements.

You can just change this template for the item and counts you need:

```
{
  "parent": "monobank:adventure/monobank_replace_lock",
  "display": {
    "icon": {
      "item": "monobank:monobank",
      "nbt": "{BlockEntityTag:{Lock:{Locked:1b}}}"
    },
    "title": {
      "translate": "monobank.advancement.monobank_full.title"
    },
    "description": {
      "translate": "monobank.advancement.monobank_full.description"
    },
    "frame": "challenge",
    "show_toast": true,
    "announce_to_chat": true,
    "hidden": false
  },
  "criteria": {
    "monobank_count": {
      "trigger": "monobank:inventory_changed",
      "conditions": {
        "item": {
          "items":[
            "minecraft:emerald"
          ],
          "count": {
            "min": 30
          }
        }
      }
    }
  },
  "requirements": [
    [
      "monobank_count"
    ]
  ]
}
```
Do not forget the title and description.

---

You can find more info on advancements here:

[https://minecraft.fandom.com/wiki/Advancement/JSON_format](https://minecraft.fandom.com/wiki/Advancement/JSON_format)
