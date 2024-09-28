# General Info
All of the below options can be enabled/disabled in the configuration files. 

An in-game configuration screen can be opened using `Alt+Q`. Some will require a client restart to change, but most can be toggled on the fly. 


# Client-Only Features
*These will work even if the mod is not installed on the server*

### Black Market
Add Shard Pouch shard count to the Black Market interface
- Has a Config option to enable/disable this feature, and to toggle between shorthand (e.g. 976K) or normal (e.g. 976382) counting formats.

<img src="https://github.com/user-attachments/assets/4bd8cd12-ea63-4bb7-aaec-3febd636e16c" width=150>

***

### Vault Modifier Icon Overlays
Easily identify which modifiers are active inside a vault.

<img src="https://github.com/user-attachments/assets/1962e2fe-de4e-41f9-ae17-79ef5be65c43" width=150>


***

### Better Descriptions
Updates some of the key description text for a lot of abilities, talents, expertises and researches to make them either clearer or to fix spelling/grammar issues. I've tried to keep the spirit of the text intact in most cases. 

Additionally, changes some Bingo vault descriptions:
- Changes "Silently" to "Peacefully"
- Replaces "Primitively Kill X" with "Kill X without Mana"
- Minor grammar/spelling fixes.

<img src="https://github.com/user-attachments/assets/3b5d6e0a-6bc7-454f-967f-ed5d49256020" width=150>
<img src="https://github.com/user-attachments/assets/22c30d9f-f153-4049-a9a0-502c78943cf2" width=150>
<img src="https://github.com/user-attachments/assets/2017c616-c746-405b-a44e-35583c2ff3eb" width=150>


***

### Better Abilities Tab
- Level/unlevel specializations directly from their own entry, not just from the parent ability (no more clicking back onto Javelin just to level Piercing Javelin!)
- Every ability now shows a full list of all levels, including overlevels
- All cooldown entries now account for how much CDR you have on your gear

<img src="https://media.discordapp.net/attachments/1278708249742282824/1282282295058894919/Screenshot_2024-09-08_200155.png?ex=66f1e7b2&is=66f09632&hm=b6e27dd671404e63886e45396be15da652fa7f1562025ee688349044d63994c7&=&format=webp&quality=lossless&width=1045&height=905" width=150>
<img src="https://media.discordapp.net/attachments/1278708249742282824/1282594072317661224/image.png?ex=66f26150&is=66f10fd0&hm=896295c7582237f73a89cb20e58b0163276381c39bbc4671296c0c0deac51240&=&format=webp&quality=lossless&width=1040&height=905" width=150>

***

### Vault Station Keybinds
Allows using keybinds to craft/forge/reroll items in the various toolstations in Vault Hunters:
- Bounty Table
- Vault Forge
- Tool Station
- Catalyst Infusion Table
- Inscription Table
- Modifier Workbench
- Vault Enchanter

Default Keybind to forge a single item: `Spacebar`
Holding `Shift` + `Spacebar` + `Right-click` will allow you to rapidly craft many items in the Vault Forge

[Preview video](https://discord.com/channels/889424759018901514/1279533819912781898/1281641708714725376)

*** 

### Skill Altars
Your **Vault Hunters** keybinds are now stored alongside your skill altar configs. This allows you to auto-switch ability hotkeys when you change your skill loadouts. This does not affect keybinds for other mods/vanilla minecraft. 
  - You will have to re-save your skill loadouts in order for this to work (I've overwritten the save handler so you don't have to change your skills in order to save them again, but just make sure you have your keybinds set before you hit save) 
  - **Please note** This does not yet automatically change your configs when you move between worlds/servers! If you change your keybinds in another world, you will have to toggle another skill in the altar to re-synchronise with your current world's keybinds

***

### Cake Vault Overlays
- Change the cake vault overlay vignette color (cycles between default pink, blue, green and yellow). 
    - Default keybind: `Ctrl + =`
- Change the cake vault overlay vignette to instead show radar icons next to cake icon at the top. 
    - Default keybind: `Ctrl + -`

Both options can also be changed in the config menu if you want to remove the keybind

<img src="https://github.com/user-attachments/assets/874e5019-4906-43d1-813e-9f0c61dfcc43" width=250>
<img src="https://github.com/user-attachments/assets/c95c22b8-0bd9-440e-969a-9838bb87a8aa" width=200>

***

### Scavenger Vaults
- Shows how many scavenger items are in your inventory on the HUD
- Highlights inventory items that are required by the current scavenger vault

<img src="https://github.com/user-attachments/assets/ff965dec-e137-48ad-8bb8-568879518788" width=200>
<img src="https://github.com/user-attachments/assets/854f0a01-cfec-414b-9244-04ceeb0fb36f" width=200>


***

### Paradox Vaults
- Shows how many Blessings are in your inventory on the HUD
- Highlights inventory blessings that are required by the current paradox vault
- Hold `SHIFT` in Paradox vaults to enlarge the gate unlock text to make it visible from a distance. 
  - Note: This is supposed to be for BUILD mode only, but it also shows up in RUN mode, which could be annoying - can be toggled in the config menu (`Alt+Q`) to mitigate this

<img src="https://github.com/user-attachments/assets/c9c00ebd-4e4d-4d0a-91d7-d7b82b7ea832" width=200>
<img src="https://github.com/user-attachments/assets/0f3096bf-399d-409b-b62a-177197ccd74a" width=200>


*** 

### Inventory Rarity Highlighter
Vault gear is highlighted according to rarity when you hold `SHIFT` while in an inventory screen or a backpack

<img src="https://cdn.discordapp.com/attachments/1278708249742282824/1289188469180076075/image2.png?ex=66f89293&is=66f74113&hm=4e4331cb6cc32e191c24f6fa53dcd6bd832170f6c1c8ae2c0869692b87c457a4&" width=200>

***

### Brazier Vaults
Brazier icons/text get larger the further away you are to improve legibility. The displayed information can also be cycled in the in-game config menu:
  - DEFAULT: Default rendering (icons, labels and descriptions)
  - MODE1: Icons are always rendered, and text only renders when you're close to the brazier
  - MODE2: Icons are always rendered, and text only renders when you hold shift
  - MODE3: Icons and labels are always rendered, and *descriptions* only render when you hold shift

***

### Bingo Vaults
The opacity of the Bingo Grid can now be configured (From `0=transparent` to `100=opaque`)

<img src="https://github.com/user-attachments/assets/e055ce7b-46ae-4441-9a10-b585a0537233" width=200>


***

### Gear Cooldowns

Vault gear that is on cooldown in your inventory can now render with a countdown timer overlayed on top. 

<img src="https://github.com/user-attachments/assets/e1f91f9b-91fd-4fb2-8b21-a3e3fd31e9b7" width=200>

***

### HUD Positioning
God Altar HUD can be moved to any position on the screen (mainly for streamers whose chat covers the objectives) 

<img src="https://github.com/user-attachments/assets/614dab79-7c82-4093-8aec-044e4a05b8fc" width=200>

***

### Inventory Magnets
- Adds a keybind to toggle magnets on/off while inside an inventory. Useful if you try to throw something out of your inventory only for it to get sucked back up by your magnet

<img src="https://github.com/user-attachments/assets/1d81c395-3884-45b7-a8d9-e122c45b5e8b" width=200>

***

### Shopping Pedestals
- Adds `Bartering` discount to shopping pedestals inside the vault. 
- Hovering over the Shopping Pedestal will show you how much gold you have in your inventory

<img src="https://media.discordapp.net/attachments/1278708249742282824/1289188468567576587/image.png?ex=66f89292&is=66f74112&hm=5ca43c9ae34a98318ddbfc33daee9c2d6f5db05e6d0c3e066d45cf41b07f7749&=&format=webp&quality=lossless&width=2000&height=837" width=200>


***

### Ability Multicasting
Multiple abilities can be bound to the same hotkey and all will fire together

***

### Chain open Booster Packs
When you select a card from a booster pack, the next booster pack in your inventory will automatically open.


***

### Virtual Dehammerizer
  - Configuration that lets you define a position in the world around which your hammer items will not work. Useful if you're prone to destroying your entire base with one click
  - Coordinates can be manually entered in the config, or you can `Ctrl + Right-click` with a `Warped Fungus on a Stick` in the world. 
  - Dehammerizer radius can be set from 5-64 blocks (default = 16). 
  - Entirely client-sided so it will work on servers too, but **only for you**

<img src="https://cdn.discordapp.com/attachments/1278708249742282824/1289410901287506021/image.png?ex=66f8b8fa&is=66f7677a&hm=021f79d5fad451555ad42433ce05cd5f07b5557643d30e1fcb0ecbfb48e1806c&" width=200>

***

### Treasure Door Labels
Adds names to treasure doors 

<img src="https://cdn.discordapp.com/attachments/1278708249742282824/1289410901853601815/image.png?ex=66f8b8fb&is=66f7677b&hm=b8ddcb6cbf2e0b5aa5fa78caa778e6ca083f71fe3c2e65f423b5a3399a0c6ebb&" width=200>

***

### Text Commands
- Use `\` commands in chat or search boxes:
  - `\leg` will enter the `✦` symbol (to search for legendary modifiers)
  - `\frozen` will enter the `❰` symbol (to search for frozen modifiers)

in AE2 terminal only (since RS doesn't support regex; RS lets you search multiple tags anyway): 
- typing `#(tag1, tag2, tag...)` will let you search for any gear modifiers in *any* order. 
  - e.g. `#(green, defensive, foil)`  will find all cards with those words in its tag. To avoid it returning results with "for every Green card in the row" you can be more specific, i.e. `#(Color: green, defensive, foil)`
  - shorthand also works: `#(green, def, res)`

[Preview Video](https://cdn.discordapp.com/attachments/1278708249742282824/1288864471405695076/2024-09-26_23-47-39.mp4?ex=66f80d93&is=66f6bc13&hm=7c85330a69212b19e85d088da83f83a18af8d2236810587b241099c329135c4c&)

***

# Client and Server Features
*These will only work if the mod is installed on the server too, but if installed on the server, vanilla clients can still connect just fine.*

### Vault Enchanter

- Adds emerald storage slot to Vault Enchanter

<img src="https://github.com/user-attachments/assets/cb799f09-9e03-4ced-b44d-80000c0f9521" width=200>
