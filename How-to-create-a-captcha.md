> [!IMPORTANT]
> Test our new captcha generator powered by Gemini using AI 💡\
> ➡️➡️➡️ [https://alonsoaliaga.com/BetterCaptcha-Generator](https://alonsoaliaga.com/BetterCaptcha-Generator) ⬅️⬅️⬅️\
> It has been trained by our Team to be able to give you a working captcha configuration for your server!
> 
> _⚠️ Make sure you test the result in your test server. Don't add it to your server without testing._

Creating a captcha is really simple.

There are two available styles you can use:
- **INVENTORY:** Inventory related captchas.
- **CHAT:** Chat/text related captchas.

Both styles will be explained in detail below.

> [!TIP]
> The default configuration comes with a lot of examples ready to be used!\
> Delete captchas.yml file to regenerate the file full of examples!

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

> [!WARNING]
> This type requires [BetterHeads](https://alonsoaliaga.com/BetterHeads) to be installed.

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
> [!IMPORTANT]
> All types above **(except BETTER_HEADS)**, supports certain item types.\
> :gem: **You can use them all in one captcha.**
> 
> The next example describes all options available:
> ```yaml
>     Items:
>     #For custom texture head you can use "CUSTOM_HEAD|<base64>|Display name"
>     - "CUSTOM_HEAD|ewogICJ0aW1lc3RhbXAiIDogMTU5NDQ0NjkyMDI5NiwKICAicHJvZmlsZUlkIiA6ICJlMWMxYTE5NDdlODY0MTRmODZiYjQyZDgyYTIxY2ZiOCIsCiAgInByb2ZpbGVOYW1lIiA6ICJBbG9uc29BbGlhZ2EiLAogICJ0ZXh0dXJlcyIgOiB7CiAgICAiU0tJTiIgOiB7CiAgICAgICJ1cmwiIDogImh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvMTY4YWE3NGNjODg1NzgwNjBkMGZlM2JkOTA4YjM0ZjY5ZjEyZTA3ZjFmODljNWRkYzE1ZTZiZjYwZjA0Y2NjNiIKICAgIH0KICB9Cn0=|&ePlugin developer"
>     #For heads from BetterHeads plugin, you can use "BETTER_HEADS|<head-id>"
>     - "BETTER_HEADS|21255"
>     #For certain items, you can specify the damage/durability, format is "MATERIAL:DAMAGE|Display name"
>     - "DIAMOND_SWORD:200|&6&lGod sword"
>     - "NETHERITE_HELMET:190|&5&lDivine helmet"
>     - "NETHERITE_AXE:90|&e&lMjolnir"
> ```
## Chat style. ✏️ **(🔰Since 0.4-BETA)**
This style uses chat to request the player to answer a question.

Available types are:
### Static 💠
This type selects a random question from the provided ones and requests the player to reply with one of the correct answers.\
Example of static type captcha:
```yaml
Captchas: #You already have this, this is one for the whole captchas.yml file. Don't copy.
  chat-static-identifier: #This is a unique id for this captcha. Can be anything (letters and dashes)
    Enabled: true
    Style: "CHAT"
    Type: "STATIC"
    Questions: #Add as many questions you want here.
      bed-question: #You can use any identifier here, but needs to be unique per question.
        Question:
          - " "
          - "  &7&oIn order to access our server. Reply the next question:"
          - "               &e&lWhat color is a minecraft bed?"
          - " "
        Replies:
        - "red"
        - "white"
      creeper-question: #You can use any identifier here, but needs to be unique.
        Question:
          - " "
          - "  &7&oIn order to access our server. Reply the next question:"
          - "       &e&lIt's a mob that explodes if you get too close."
          - " "
        Replies:
        - "CREEPER"
```
### Math 💠
This type selects a random math problem from the provided ones **(using the provided operation)** and requests the player to reply with one of the correct answers.
> [!NOTE]
> 🔢 Available operation: ADDITION, SUBTRACTION, MULTIPLICATION and DIVISION

Example of math type captcha:
```yaml
Captchas: #You already have this, this is one for the whole captchas.yml file. Don't copy.
  chat-math-identifier: #This is a unique id for this captcha. Can be anything (letters and dashes)
    Enabled: true
    Style: "CHAT"
    Type: "MATH"
    Questions: #Add as many questions you want here.
      addition-question: #You can use any identifier here, but needs to be unique.
        Operation: "ADDITION"
        Question:
          - " "
          - "  &7&oIn order to access our server. Reply the next question:"
          - "                 &e&lWhat's the result of: {OPERATION}?"
          - " "
      subtraction-question: #You can use any identifier here, but needs to be unique.
        Operation: "SUBTRACTION"
        Question:
          - " "
          - "  &7&oIn order to access our server. Reply the next question:"
          - "                  &e&lWhat's the result of: {OPERATION}?"
          - " "
      multiplication-question: #You can use any identifier here, but needs to be unique.
        Operation: "MULTIPLICATION"
        Question:
          - " "
          - "  &7&oIn order to access our server. Reply the next question:"
          - "                  &e&lWhat's the result of: {OPERATION}?"
          - " "
      division-question: #You can use any identifier here, but needs to be unique.
        Operation: "DIVISION"
        Question:
          - " "
          - "  &7&oIn order to access our server. Reply the next question:"
          - "                  &e&lWhat's the result of: {OPERATION}?"
          - " "
```
### Placeholder 💠
This type selects a random question from the provided ones and requests the player to reply with one of the correct answers.
> [!NOTE]
> ⚠️ This type, allows using placeholders in `Replies` list. (Parsed when question is sent, not player input).

Example of placeholder type captcha:
```yaml
Captchas: #You already have this, this is one for the whole captchas.yml file. Don't copy.
  chat-placeholder-identifier: #This is a unique id for this captcha. Can be anything (letters and dashes)
    Enabled: true
    Style: "CHAT"
    Type: "PLACEHOLDER"
    Questions: #Add as many questions you want here.
      name-question: #You can use any identifier here, but needs to be unique.
        Question:
          - " "
          - "  &7&oIn order to access our server. Follow instructions:"
          - "               &e&lType your player name 3 times."
          - " "
        Replies: #Any of these options are allowed as correct answer.
          - "%player_name% %player_name% %player_name%" #This will require player to type: AlonsoAliaga AlonsoAliaga AlonsoAliaga
          - "%player_name%%player_name%%player_name%" #This will require player to type: AlonsoAliagaAlonsoAliagaAlonsoAliaga
      hard-name-question: #You can use any identifier here, but needs to be unique.
        Question:
          - " "
          - "  &7&oIn order to access our server. Follow instructions:"
          - "      &e&lType your player name 2 times and number 7."
          - " "
        Replies:
          - "%player_name% %player_name% 7" #This will require player to type: AlonsoAliaga AlonsoAliaga 7
          - "%player_name%%player_name%7" #This will require player to type: AlonsoAliagaAlonsoAliaga7
```
### Unscramble 💠
This type selects a random question from the provided ones and requests the player to reply with one of the correct answers.
> [!NOTE]
> ⚠️ This type scrambles one of the provided words and requests player to unscramble it.

Example of unscramble type captcha:
```yaml
Captchas: #You already have this, this is one for the whole captchas.yml file. Don't copy.
  chat-unscramble-identifier: #This is a unique id for this captcha. Can be anything (letters and dashes)
    Enabled: true
    Style: "CHAT"
    Type: "UNSCRAMBLE"
    Questions: #Add as many questions you want here.
      materials-question: #You can use any identifier here, but needs to be unique.
        Words:
        - "EYE OF ENDER"
        - "OBSIDIAN"
        - "BEDROCK"
        - "IRON INGOT"
        - "GOLD INGOT"
        - "DIAMOND ORE"
        Question:
          - " "
          - "  &7&oIn order to access our server. Order the next word:"
          - "                        &e&l{SCRAMBLED}"
          - " "
      mobs-question: #You can use any identifier here, but needs to be unique.
        Words:
        - "ZOMBIE"
        - "ENDERMAN"
        - "SILVERFISH"
        - "PHANTOM"
        - "GIANT"
        - "WARDEN"
        - "CHICKEN"
        - "SKELETON"
        - "ENDERDRAGON"
        Question:
          - " "
          - "  &7&oIn order to access our server. Order the next word:"
          - "                        &e&l{SCRAMBLED}"
          - " "
```
### Sequence 💠
This type selects a random question from the provided ones and requests the player to reply with one of the correct answers.
> [!NOTE]
> ⚠️ This type creates a sequence with the provided operations.

**How it works?**
1) Plugin selects a random operation from `Operations` (Available ones: `+`, `-` and `*`).
2) Plugin selects a number and applies operation N times.
3) Plugin hides one of the numbers and sends the rest to the player.
3) Plugin requests the correct answer to the player.

**Question:** 2, 5, __, 11, 14\
**Answer:** 8\
**Reason:** 2+3=5, 5+3=8, 8+3=11, 11+3=14 (Missing number is 8)

Example of sequence type captcha:
```yaml
Captchas: #You already have this, this is one for the whole captchas.yml file. Don't copy.
  chat-sequence-identifier: #This is a unique id for this captcha. Can be anything (letters and dashes)
    Enabled: true
    Style: "CHAT"
    Type: "SEQUENCE"
    Questions: #Add as many questions you want here.
      all-operations-question: #You can use any identifier here, but needs to be unique.
        Sequence-length: 5
        Operations:
          - "*"
          - "-"
          - "+"
        Question:
          - " "
          - "  &7&oIn order to access our server. Complete the sequence:"
          - "                        &e&l{SEQUENCE}"
          - " "
      addition-and-subtraction-question: #You can use any identifier here, but needs to be unique.
        Sequence-length: 6
        Operations:
          - "-"
          - "+"
        Question:
          - " "
          - "  &7&oIn order to access our server. Complete the sequence:"
          - "                        &e&l{SEQUENCE}"
          - " "
```
### Reverse message 💠
This type selects a random question from the provided ones and requests the player to reply with one of the correct answers.
> [!NOTE]
> ⚠️ This type creates a string that is the reversed version of a string.

**How it works?**
1) Plugin selects a random string from the provided list.
2) Plugin scrambles the string.
3) Plugin sends the result to the player.
3) Plugin requests the correct answer to the player.

**Selected string:** EMERALD ORE\
**Question:** ERO DLAREME\
**Correct answer:** EMERALD ORE

Example of reverse message type captcha:
```yaml
Captchas: #You already have this, this is one for the whole captchas.yml file. Don't copy.
  chat-reverse-message-identifier: #This is a unique id for this captcha. Can be anything (letters and dashes)
    Enabled: true
    Style: "CHAT"
    Type: "REVERSE_MESSAGE"
    Questions: #Add as many questions you want here.
      materials-question: #You can use any identifier here, but needs to be unique.
        Messages:
          - "DIAMOND ORE"
          - "EMERALD ORE"
          - "ROTTEN FLESH"
          - "EYE OF ENDER"
          - "OBSIDIAN"
          - "BOOK AND QUILL"
          - "ENDERPEARL"
          - "COPPER INGOT"
        Question:
          - " "
          - "  &7&oIn order to access our server. Reverse this message:"
          - "                        &e&l{MESSAGE}"
          - " "
      mobs-question: #You can use any identifier here, but needs to be unique.
        Messages:
          - "SKELETON"
          - "ZOMBIE"
          - "VILLAGER"
          - "IRONGOLEM"
          - "ENDERDRAGON"
          - "ENDERMITE"
          - "WARDEN"
          - "WITHER SKELETON"
        Question:
          - " "
          - "  &7&oIn order to access our server. Reverse this message:"
          - "                        &e&l{MESSAGE}"
          - " "
```
### Count length 💠
This type selects a random question from the provided ones and requests the player to reply with one of the correct answers.
> [!NOTE]
> ⚠️ This type creates selects a string and request the player to count it.

**How it works?**
1) Plugin selects a random string from the provided list.
2) Plugin counts the string.
3) Plugin requests the correct answer to the player.

**Selected string:** BOOK AND QUILL\
**Correct answer:** 14

Example of count length type captcha:
```yaml
Captchas: #You already have this, this is one for the whole captchas.yml file. Don't copy.
  chat-count-length-identifier: #This is a unique id for this captcha. Can be anything (letters and dashes)
    Enabled: true
    Style: "CHAT"
    Type: "COUNT_LENGTH"
    Questions: #Add as many questions you want here.
      materials-question: #You can use any identifier here, but needs to be unique.
        Words:
          - "DIAMOND ORE"
          - "EMERALD ORE"
          - "ROTTEN FLESH"
          - "EYE OF ENDER"
          - "OBSIDIAN"
          - "BOOK AND QUILL"
          - "ENDERPEARL"
          - "COPPER INGOT"
          - "%player_name%"
        Question:
          - " "
          - "  &7&oIn order to access our server. Count the letters:"
          - "                      &e&l{MESSAGE}"
          - " "
      mobs-question: #You can use any identifier here, but needs to be unique.
        Words:
          - "SKELETON"
          - "ZOMBIE"
          - "VILLAGER"
          - "IRONGOLEM"
          - "ENDERDRAGON"
          - "ENDERMITE"
          - "WARDEN"
          - "WITHER SKELETON"
          - "%player_name%"
        Question:
          - " "
          - "  &7&oIn order to access our server. Count the letters:"
          - "                      &e&l{MESSAGE}"
          - " "
```
### Order numbers 💠
This type selects a random question from the provided ones and requests the player to reply with one of the correct answers.
> [!NOTE]
> ⚠️ This type creates a sequence of random numbers that needs to be ordered by player.

**How it works?**
1) Plugin creates a sequence of N random numbers.
2) Plugin requests the player to order it. (Increasing or decreasing order)

**Selected string:** 5, 23, 40, 32, 11\
**Correct answer:** 5, 11, 23, 32, 40 (Supports separated by ` `, `, `, ` , ` and without space)

Example of order numbers type captcha:
```yaml
Captchas: #You already have this, this is one for the whole captchas.yml file. Don't copy.
  chat-order-numbers-identifier: #This is a unique id for this captcha. Can be anything (letters and dashes)
    Enabled: true
    Style: "CHAT"
    Type: "ORDER_NUMBERS"
    Questions: #Add as many questions you want here.
      increase-order-question: #You can use any identifier here, but needs to be unique.
        Length: 5
        Increasing-order: true
        Question:
          - " "
          - "  &7&oIn order to access our server. Arrange the numbers in"
          - "                  &7&oincreasing order:"
          - " "
          - "                &e&l{NUMBERS}"
          - " "
          - " "
      decrease-order-question: #You can use any identifier here, but needs to be unique.
        Length: 5
        Increasing-order: false
        Question:
          - " "
          - "  &7&oIn order to access our server. Arrange the numbers in"
          - "                  &7&odecreasing order:"
          - " "
          - "                &e&l{NUMBERS}"
          - " "
```
### Order letters 💠
This type selects a random question from the provided ones and requests the player to reply with one of the correct answers.
> [!NOTE]
> ⚠️ This type creates a sequence of random letters that needs to be ordered by player from A to Z or Z to A.

**How it works?**
1) Plugin creates a sequence of N random letters.
2) Plugin requests the player to order it. (From A-Z or Z-A)

**Selected string:** D, L, B, P, R\
**Correct answer:** B, D, L, P, R (Supports separated by ` `, `, `, ` , ` and without space)

Example of order letters type captcha:
```yaml
Captchas: #You already have this, this is one for the whole captchas.yml file. Don't copy.
  chat-order-letters-identifier: #This is a unique id for this captcha. Can be anything (letters and dashes)
    Enabled: true
    Style: "CHAT"
    Type: "ORDER_LETTERS"
    Questions: #Add as many questions you want here.
      a-to-z-question: #You can use any identifier here, but needs to be unique.
        Min-letters: 2
        Max-letters: 4
        From-a-to-z: true
        Question:
          - " "
          - "  &7&oIn order to access our server. Order the next sequence"
          - "                  &7&oin order from A to Z."
          - " "
          - "                    &e&l{LETTERS}"
          - " "
      z-to-a-question: #You can use any identifier here, but needs to be unique.
        Min-letters: 2
        Max-letters: 4
        From-a-to-z: false
        Question:
          - " "
          - "  &7&oIn order to access our server. Order the next sequence"
          - "                  &7&oin order from Z to A."
          - " "
          - "                    &e&l{LETTERS}"
          - " "
```
### Match pattern 💠
This type selects a random question from the provided ones and requests the player to reply with one of the correct answers.
> [!NOTE]
> ⚠️ This type creates a random pattern with the provided characters for the player to guess.

**How it works?**
1) Plugin creates a pattern of N random characters.
2) Plugin repeats the pattern to confuse the player.
2) Plugin requests the player to find the pattern.

**Available characters:** # $ % & * ¿ ? @\
**Random pattern:** `$#*?$`\
**Send to player:** `$#*?$$#*?$$#*?$$#*?$`\
**Correct answer:** `$#*?$`

Example of match pattern type captcha:
```yaml
Captchas: #You already have this, this is one for the whole captchas.yml file. Don't copy.
  chat-match-pattern-identifier: #This is a unique id for this captcha. Can be anything (letters and dashes)
    Enabled: true
    Style: "CHAT"
    Type: "MATCH_PATTERN"
    Questions: #Add as many questions you want here.
      symbols-question: #You can use any identifier here, but needs to be unique.
        Characters:
          - "#"
          - "$"
          - "%"
          - "&"
          - "*"
          - "¿"
          - "?"
          - "@"
        Min-length: 2
        Max-length: 5
        Min-sample-length: 3
        Max-sample-length: 5
        Question:
          - " "
          - "  &7&oIn order to access our server. Continue the pattern:"
          - " "
          - "              &e&l{PATTERN}"
          - " "
      letters-question: #You can use any identifier here, but needs to be unique.
        Characters:
          - "A"
          - "B"
          - "C"
          - "D"
          - "E"
          - "F"
          - "G"
          - "X"
          - "Y"
          - "Z"
        Min-length: 2
        Max-length: 5
        Min-sample-length: 3
        Max-sample-length: 5
        Question:
          - " "
          - "  &7&oIn order to access our server. Continue the pattern:"
          - " "
          - "              &e&l{PATTERN}"
          - " "
```
### Sum digits 💠
This type selects a random question from the provided ones and requests the player to reply with one of the correct answers.
> [!NOTE]
> ⚠️ This type creates a random sequence of numbers and request the sum of all digits. (Digits, NOT numbers)

**How it works?**
1) Plugin creates a sequence of N random numbers.
2) Plugin sums all digits in the numbers.
2) Plugin requests the player the correct answer.

**Random numbers:** 3, 7, 10, 5\
**Calculated sum:** 3 + 7 = 10 + (1+0) = 11 + 5 = 16\
**Send to player:** `3, 7, 10, 5`\
**Correct answer:** `16`

Example of sum digits type captcha:
```yaml
Captchas: #You already have this, this is one for the whole captchas.yml file. Don't copy.
  chat-sum-digits-identifier: #This is a unique id for this captcha. Can be anything (letters and dashes)
    Enabled: true
    Style: "CHAT"
    Type: "SUM_DIGITS"
    Questions: #Add as many questions you want here.
      symbols-question: #You can use any identifier here, but needs to be unique.
        Min-numbers: 2
        Max-numbers: 4
        Min-number-length: 1
        Max-number-length: 2
        Question:
          - " "
          - "  &7&oIn order to access our server. Answer the request:"
          - " "
          - "             &eSum all digits provided below."
          - "                &e&l{NUMBERS}"
          - " "
```
### Count letters 💠
This type selects a random question from the provided ones and requests the player to reply with one of the correct answers.
> [!NOTE]
> ⚠️ This type selects a random word from the ones provided and request the amount of times a letter is repeated.

**How it works?**
1) Plugin selects a random word from the ones provided.
2) Plugin counts the letters and the times they are repeated.
3) Plugin tells the player which letter to count.
4) Plugin requests the player the correct answer.

**Selected word:** EYE OF ENDER\
**Selected character:** E\
**Times it's repeated:** 4\
**Correct answer:** `4`

Example of count letters type captcha:
```yaml
Captchas: #You already have this, this is one for the whole captchas.yml file. Don't copy.
  chat-count-letters-identifier: #This is a unique id for this captcha. Can be anything (letters and dashes)
    Enabled: true
    Style: "CHAT"
    Type: "COUNT_LETTERS"
    Questions: #Add as many questions you want here.
      materials-question: #You can use any identifier here, but needs to be unique.
        Words:
          - "DIAMOND ORE"
          - "EMERALD ORE"
          - "ROTTEN FLESH"
          - "EYE OF ENDER"
          - "OBSIDIAN"
          - "BOOK AND QUILL"
          - "ENDERPEARL"
          - "COPPER INGOT"
          - "%player_name%"
        Question:
          - " "
          - "  &7&oIn order to access our server. Count how many times"
          - "          &7&othe letter &e{LETTER} &7&ois repeated:"
          - " "
          - "                      &e&l{MESSAGE}"
          - " "
      mobs-question: #You can use any identifier here, but needs to be unique.
        Words:
          - "SKELETON"
          - "ZOMBIE"
          - "VILLAGER"
          - "IRONGOLEM"
          - "ENDERDRAGON"
          - "ENDERMITE"
          - "WARDEN"
          - "WITHER SKELETON"
          - "%player_name%"
        Question:
          - " "
          - "  &7&oIn order to access our server. Count how many times"
          - "          &7&othe letter &e{LETTER} &7&ois repeated:"
          - " "
          - "                      &e&l{MESSAGE}"
          - " "
```
### Select number 💠
This type selects a random question from the provided ones and requests the player to reply with one of the correct answers.
> [!NOTE]
> ⚠️ This type creates a sequence of random numbers and requests the correct answer based on the number type required.

> 🔢 Available `Number-type` are: HIGHEST, LOWEST, EVEN and ODD

**How it works?**
1) Plugin creates a random sequence of numbers.
2) Plugin selects the correct answer based on the number type.
3) Plugin tells the player the sequence and what to search.
4) Plugin requests the player the correct answer.

**Selected number type:** HIGHEST\
**Numbers:** 12, 56, 25, 34, 5\
**Correct answer:** `56`

**Selected number type:** EVEN\
**Numbers:** 23, 55, 13, 38, 3\
**Correct answer:** `38`

Example of select number type captcha:
```yaml
Captchas: #You already have this, this is one for the whole captchas.yml file. Don't copy.
  chat-select-number-identifier: #This is a unique id for this captcha. Can be anything (letters and dashes)
    Enabled: true
    Style: "CHAT"
    Type: "SELECT_NUMBER"
    Questions: #Add as many questions you want here.
      highest-question: #You can use any identifier here, but needs to be unique.
        Number-type: "HIGHEST" #Allowed HIGHEST,LOWEST,EVEN,ODD
        Question:
          - " "
          - "  &7&oIn order to access our server. Type the highest number"
          - "            &7&oin the following sequence:"
          - " "
          - "                &e&l{SEQUENCE}"
          - " "
      lowest-question: #You can use any identifier here, but needs to be unique.
        Number-type: "LOWEST" #Allowed HIGHEST,LOWEST,EVEN,ODD
        Question:
          - " "
          - "  &7&oIn order to access our server. Type the lowest number"
          - "            &7&oin the following sequence:"
          - " "
          - "                &e&l{SEQUENCE}"
          - " "
      even-question: #You can use any identifier here, but needs to be unique.
        Number-type: "EVEN" #Allowed HIGHEST,LOWEST,EVEN,ODD
        Question:
          - " "
          - "  &7&oIn order to access our server. Type the even number"
          - "            &7&oin the following sequence:"
          - " "
          - "                &e&l{SEQUENCE}"
          - " "
      odd-question: #You can use any identifier here, but needs to be unique.
        Number-type: "ODD" #Allowed HIGHEST,LOWEST,EVEN,ODD
        Question:
          - " "
          - "  &7&oIn order to access our server. Type the odd number"
          - "            &7&oin the following sequence:"
          - " "
          - "                &e&l{SEQUENCE}"
          - " "
```
### Type without 💠
This type selects a random question from the provided ones and requests the player to reply with one of the correct answers.
> [!NOTE]
> ⚠️ This type selects a random string from the ones provided and requests the player to type it again but removing a letter.

**How it works?**
1) Plugin selects a word.
2) Plugin selects a letter to remove.
3) Plugin tells the player the word and what to remove.
4) Plugin requests the player the correct answer.

**Selected word:** `COPPER INGOT`\
**Letter:** `O`\
**Correct answer:** `CPPER INGT`

Example of type without type captcha:
```yaml
Captchas: #You already have this, this is one for the whole captchas.yml file. Don't copy.
  chat-type-without-identifier: #This is a unique id for this captcha. Can be anything (letters and dashes)
    Enabled: true
    Style: "CHAT"
    Type: "TYPE_WITHOUT"
    Questions: #Add as many questions you want here.
      materials-question: #You can use any identifier here, but needs to be unique.
        Words:
          - "DIAMOND ORE"
          - "EMERALD ORE"
          - "ROTTEN FLESH"
          - "EYE OF ENDER"
          - "OBSIDIAN"
          - "BOOK AND QUILL"
          - "ENDERPEARL"
          - "COPPER INGOT"
          - "%player_name%"
        Question:
          - " "
          - "  &7&oIn order to access our server. Type the message"
          - "           &7&obut removing letter &e{LETTER}&7&o:"
          - " "
          - "                &e&l{MESSAGE}"
          - " "
      mobs-question: #You can use any identifier here, but needs to be unique.
        Words:
          - "SKELETON"
          - "ZOMBIE"
          - "VILLAGER"
          - "IRONGOLEM"
          - "ENDERDRAGON"
          - "ENDERMITE"
          - "WARDEN"
          - "WITHER SKELETON"
          - "%player_name%"
        Question:
          - " "
          - "  &7&oIn order to access our server. Type the message"
          - "           &7&obut removing letter &e{LETTER}&7&o:"
          - " "
          - "                &e&l{MESSAGE}"
          - " "
```
### Type numbers 💠
This type selects a random question from the provided ones and requests the player to reply with one of the correct answers.
> [!NOTE]
> ⚠️ This type selects numbers (names) to make a sequence and requests the player to type them as numbers.

**How it works?**
1) Plugin selects numbers to make a sequence.
2) Plugin tells the player the sequence.
3) Plugin requests the player the correct answer.

**Selected numbers:** `Five Two Eight Nine Zero`\
**Correct answer:** `5 2 8 9 0`

Example of type numbers type captcha:
```yaml
Captchas: #You already have this, this is one for the whole captchas.yml file. Don't copy.
  chat-type-numbers-identifier: #This is a unique id for this captcha. Can be anything (letters and dashes)
    Enabled: true
    Style: "CHAT"
    Type: "TYPE_NUMBERS"
    Questions: #Add as many questions you want here.
      numbers-question: #You can use any identifier here, but needs to be unique.
        Min-numbers: 3
        Max-numbers: 5
        Allow-repetition: true #If set to false, and numbers amount is greater than numbers list, it will allow repetitions.
        Numbers:
          - "Zero=0"
          - "One=1"
          - "Two=2"
          - "Three=3"
          - "Four=4"
          - "Five=5"
          - "Six=6"
          - "Seven=7"
          - "Eight=8"
          - "Nine=9"
        Question:
          - " "
          - "  &7&oIn order to access our server. Type the numbers:"
          - " "
          - "             &e&l{SEQUENCE}"
          - " "
```
### Number comparison 💠
This type selects a random question from the provided ones and requests the player to reply with one of the correct answers.
> [!NOTE]
> ⚠️ This type selects numbers two random number and requests the player to type the correct symbol.

**How it works?**
1) Plugin selects two random numbers.
2) Plugin tells the player the statement.
3) Plugin requests the player the correct symbol.

**Selected numbers:** `56 __ 25`\
**Correct answer:** `>`

**Selected numbers:** `87 __ 87`\
**Correct answer:** `=`

Example of number comparison type captcha:
```yaml
Captchas: #You already have this, this is one for the whole captchas.yml file. Don't copy.
  chat-number-comparison-identifier: #This is a unique id for this captcha. Can be anything (letters and dashes)
    Enabled: true
    Style: "CHAT"
    Type: "NUMBER_COMPARISON"
    Questions: #Add as many questions you want here.
      sequence-question: #You can use any identifier here, but needs to be unique.
        Question:
          - " "
          - "  &7&oIn order to access our server. Complete the comparison"
          - "       &7&owith greater than, lower than or equal symbol:"
          - " "
          - "             &e&l{COMPARISON}"
          - " "
```
### Complete math 💠
This type selects a random question from the provided ones and requests the player to reply with one of the correct answers.
> [!NOTE]
> ⚠️ This type shows a math problem that needs to be completed.

**Selected equation:** `56 - 25 = __`\
**Correct answer:** `31`

**Selected equation:** `35 / __ = 5`\
**Correct answer:** `7`

Example of complete math type captcha:
```yaml
Captchas: #You already have this, this is one for the whole captchas.yml file. Don't copy.
  chat-complete-math-identifier: #This is a unique id for this captcha. Can be anything (letters and dashes)
    Enabled: true
    Style: "CHAT"
    Type: "COMPLETE_MATH"
    Questions: #Add as many questions you want here.
      equation-question: #You can use any identifier here, but needs to be unique.
        Operations:
          - "+"
          - "-"
          - "x"
          - "/"
        Question:
          - " "
          - "  &7&oIn order to access our server. Complete the missing"
          - "               &7&ovalue in the next equation:"
          - " "
          - "                  &e&l{EQUATION}"
          - " "
```
### Identify color 💠
This type selects a random question from the provided ones and requests the player to reply with one of the correct answers.
> [!NOTE]
> ⚠️ This type shows a text and requires the player to type which color is used.

**Text:** `&6&lGreen`\
**Correct answer:** `gold`

**Selected equation:** `&9&lRed`\
**Correct answer:** `blue`

Example of idenfity color type captcha:
```yaml
Captchas: #You already have this, this is one for the whole captchas.yml file. Don't copy.
  chat-idenfity-color-identifier: #This is a unique id for this captcha. Can be anything (letters and dashes)
    Enabled: true
    Style: "CHAT"
    Type: "IDENTIFY_COLOR"
    Questions: #Add as many questions you want here.
      color-question: #You can use any identifier here, but needs to be unique.
        Time: 10
        Colors:
          - "a=lime,green,light green,bright green"
          - "b=aqua,light blue"
          - "c=red"
          - "d=pink"
          - "e=yellow"
          - "f=white"
          - "0=black"
          - "1=dark blue,navy"
          - "2=dark green"
          - "3=dark aqua,teal"
          - "4=dark red,maroon"
          - "5=purple"
          - "6=orange,gold,golden"
          - "7=grey,silver,light grey,gray,light gray"
          - "8=dark grey,grey,gray,dark gray"
          - "9=indigo,blue"
        Question:
          - " "
          - "  &7&oIn order to access our server. Type the color of text:"
          - " "
          - "                        &{COLOR}&l{COLOR_NAME}"
          - " "
```