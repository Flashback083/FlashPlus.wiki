| Usage | perm | Description  |
| --- | --- | --- |
| `/deletebox <box/confirm> [player]` | flashplus.command.deletebox | Delete a box for a player. (flashplus.deletebox.other to delete other player than you) |
| `/swapbox <box1> <box2> [player]` | flashplus.command.swapbox | Swap 2 boxs (flashplus.swapbox.other to swap box for other players) |
| `/devolve <slot> [player]` | flashplus.command.devolve | Reverse of the evolution. (flashplus.devolve.other for unvolve other player's pokemon) |
| `/pokedexmodify <give/remove/set> <player> <pokemon/percentage>` | flashplus.command.pokedexmodify | Change the data of pokedex, give/remove need pokemon national pokedex, set need value in % (0-100) |
| `/trainerflashmode <set/remove>` | flashplus.command.trainerflashmode | The trainer will have the FlashModeEnable, with that, when a player lose versus the trainer, his data will not be save and the player can battle trainer again until he win. (Example : once per day, but if lose he can try again and if win, then cooldown will start) |
| `/multiplebattle <set/remove>` | flashplus.command.multiplebattle | The trainer will have the multiplebattle enable, with that, when the trainer will battle the player, now other players can battle it at same times like if the trainer isnt in battle. |
| `/pokecolor <slot> [nickname]` | flashplus.command.pokecolor | Rename the pokemon with color node support. Limited to 11 characters. To use style node, use `&<color>&<format>`. so /pokecolor <slot> &4&lSnivy does a bold dark red name <br> You need FlashSpec installed to make this command work ! |
| `/npccooldown <time in minutes> <global/users>` | flashplus.command.npccooldown | Command that allow you to setup an interact cooldown for Pixelmon NPC like : Trader/Chatting/NurseJoy/Relearner/ShopKeeper/Tutor/Statues. Use global for one timer for all players or users for per users cooldown |
| `/trainermoney <amount>` | flashplus.command.trainermoney | Set the money you want to give to the player when he win against a trainer with Multiple battle mode enable. |
| `/flashplus reload` | flashplus.command.flashplus | Reload the config |
| `/pbattle <player1> <player2>` | flashplus.command.pbattle | Start a battle with the battlerule choice screen |
| `/redchainrecharge <player> <slot>` | flashplus.command.redchainrecharge | Add one charge to one of lake pokemon |
| `/playerstoragereload <party/pc> <uuid>` | flashplus.command.playerstoragereload | Reload in real time the player pokemon's data, command in BETA. |
| `/entityuuid` | flashplus.command.entityuuid | Display the uuid of the entity you looking at, with easy way to copy it |
| `/editor [player]` | flashplus.command.editor | Open the pixelmon editor without the item, to open player, use this extra perm: `flashplus.editor.others`  |
| `/laker <slot>` | flashplus.command.laker | Display how many ruby was created by this legendary |
| `/mewr <slot>` | flashplus.command.mewr | Display how many times Mew was cloned |