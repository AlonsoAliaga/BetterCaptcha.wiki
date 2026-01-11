Creating a captcha is easy.
> :warning: The default configuration comes with a lot of examples ready to be used!\
⛔ Delete captchas.yml file to regenerate the file full of examples!

Available styles:
- INVENTORY
- CHAT

Both styles will be explained in the detail below.

## Inventory style. 🖼️
This style uses inventory to request the player to click a specific item.

Available types are:
### Unique 💠
This type selects one of the items in the `Items` section as correct item and request player to click it.\
Example of unique type captcha:
```yaml
Captchas: #You already have this, this is one for the whole captchas.yml file. Don't copy.
  unique-captcha-identifier: #This is a unique id for this captcha. Can be anything (letters and dashes)
    Enabled: true
    Style: "INVENTORY"
    Type: "UNIQUE"
    Title: "&8Click the {NAME}!"
    Items:
    - "DIAMOND"
    - "EMERALD"
    - "ENDER_EYE"
```
### Random 💠
This type selects specified amount of items from the `Items` section as to display and selects one as correct item and request player to click it.\
Example of random type captcha:
```yaml
Captchas: #You already have this, this is one for the whole captchas.yml file. Don't copy.
  random-captcha-identifier: #This is a unique id for this captcha. Can be anything (letters and dashes)
    Enabled: true
    Style: "INVENTORY"
    Type: "RANDOM"
    Title: "&8Click the {NAME}!"
    #Amount of items that will be displayed ADDITIONAL to the correct item. If amount if 4, then you'll see 1 (correct item) + 4 (incorrect items) = 5 items.
    #If materials list is lower than amount specified (If Amount is 4, you need at least 5 valid items, one will be the correct item), then captcha will be disabled. (Due to security reasons)
    Amount: 6
    Items:
    - "DIAMOND"
    - "DIAMOND_HELMET"
    - "DIAMOND_CHESTPLATE"
    - "DIAMOND_LEGGINGS"
    - "DIAMOND_BOOTS"
    - "DIAMOND_PICKAXE"
    - "DIAMOND_SWORD"
    - "DIAMOND_AXE"
    - "DIAMOND_HORSE_ARMOR"
```
### Static 💠
This type selects specified amount of items from the `Items` section as to display.\
The specified item in `Selected` option is selected as correct item. The player is requested to click it.\
Example of static type captcha:
```yaml
Captchas: #You already have this, this is one for the whole captchas.yml file. Don't copy.
  static-captcha-identifier: #This is a unique id for this captcha. Can be anything (letters and dashes)
    Enabled: true
    Style: "INVENTORY"
    Type: "STATIC"
    Selected: "CHICKEN"
    Title: "&8Click the {NAME}!"
    #Amount of items that will be displayed ADDITIONAL to the correct item. If amount if 4, then you'll see 1 (correct item) + 4 (incorrect items) = 5 items.
    #If materials list is lower than amount specified (If Amount is 4, you need at least 5 valid items, one will be the correct item), then captcha will be disabled. (Due to security reasons)
    Amount: 6
    Items:
    - "RAW_BEEF"
    - "COOKED_BEEF"
    - "BREAD"
    - "MELON_BLOCK"
    - "RAW_FISH"
    - "MUSHROOM_SOUP"
    - "CARROT_ITEM"
    - "BEEF"
    - "SALMON"
    - "COD"
    - "COOKED_FISH"
```
### Better heads 💠
This type selects specified amount of items from the `Items` section as to display.\
The specified item in `Selected` option is selected as correct item. The player is requested to click it.
> :warning: This type requires [BetterHeads](https://alonsoaliaga.com/BetterHeads) to be installed.

Example of better heads type captcha:
```yaml
Captchas: #You already have this, this is one for the whole captchas.yml file. Don't copy.
  better-heads-captcha-identifier: #This is a unique id for this captcha. Can be anything (letters and dashes)
    Enabled: true
    Style: "INVENTORY"
    Type: "BETTER_HEADS"
    Title: "&8Click the {NAME}!"
    #Amount of heads that will be displayed in total. One will be selected as correct item.
    Amount: 15
```
### ⚠️ IMPORTANT
All types above **(except BETTER_HEADS)**, supports certain item types.
> :gem: **You can use them all in one captcha.**

The next example describes all options available:
```yaml
    Items:
    #For custom texture head you can use "CUSTOM_HEAD|<base64>|Display name"
    - "CUSTOM_HEAD|ewogICJ0aW1lc3RhbXAiIDogMTU5NDQ0NjkyMDI5NiwKICAicHJvZmlsZUlkIiA6ICJlMWMxYTE5NDdlODY0MTRmODZiYjQyZDgyYTIxY2ZiOCIsCiAgInByb2ZpbGVOYW1lIiA6ICJBbG9uc29BbGlhZ2EiLAogICJ0ZXh0dXJlcyIgOiB7CiAgICAiU0tJTiIgOiB7CiAgICAgICJ1cmwiIDogImh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvMTY4YWE3NGNjODg1NzgwNjBkMGZlM2JkOTA4YjM0ZjY5ZjEyZTA3ZjFmODljNWRkYzE1ZTZiZjYwZjA0Y2NjNiIKICAgIH0KICB9Cn0=|&ePlugin developer"
    #For heads from BetterHeads plugin, you can use "BETTER_HEADS|<head-id>"
    - "BETTER_HEADS|21255"
    #For certain items, you can specify the damage/durability, format is "MATERIAL:DAMAGE|Display name"
    - "DIAMOND_SWORD:200|&6&lGod sword"
    - "NETHERITE_HELMET:190|&5&lDivine helmet"
    - "NETHERITE_AXE:90|&e&lMjolnir"
```
## Chat style. ✏️ **(🔰Since 0.4-BETA)**
This style uses inventory to request the player to answer a question.

Editing