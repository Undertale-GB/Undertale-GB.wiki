GB Studio has a global variable limit of 512 variables, but since we reuse basically every variable, we probably won't reach that limit. Here is a list of all the global variables used and their different uses.

***


|ID|Name|In Use?|Notes|
|---|----|----|----|
|000|Progress|Yes|Used to track the player's progress through the game<br>For example, when the puzzle in room 05 is solved, Progress is set to "5"|
|001|Gamestate|Unused|Prev. used to track if the player is in a battle|
|002|Current HP|Yes||
|003|Max HP|Yes||
|004|Counter|Unused|Prev. used to count the number of frames an attack has been active|
|005|NextLine|TBR|Used for deciding current enemy speech bubble text ID<br>To be removed during battle system rewrite|
|006|Round No.|TBR|Used to store the number of battle rounds that have passed<br>To be removed during battle system rewrite|
|007|MenuMain|TBR|Used to store the player's selection in the main battle menu<br><br>1=Fight<br>2 = Act<br>3 = Item<br>4 = Mercy<br><br>To be removed during battle system rewrite|
|008|MenuSub|TBR|Used to store the player's selection in the sub-menu, the menu inside the text box<br>To be removed during battle system rewrite|
|009|InSubMenu|TBR|Boolean value, is true if player is currently in a battle submenu<br>To be removed during battle system rewrite|
|010|room_local_01|?||
|011|room_local_02|?||
|012|room_local_03|?||
|013|room_local_04|?||
|014|room_local_05|?||
|015|global_temp_var|Yes|Used as a thread-independent temporary variable, may have unexpected values|
|016|Gold(money)|Yes|Used to store player's money|
|017|Level|Yes||
|018|global_temp_var2|Yes|Used as a thread-independent temporary variable, may have unexpected values|
|019|Name1|Yes|Array to store player name, may be compressible to 2 vars|
|020|Name2|Yes|---|
|021|Name3|Yes|---|
|022|Name4|Yes|---|
|023|Name5|Yes|---|
|024|Name6|Yes|end of name array|
|025|global_temp_var3|?|Used as a thread-independent temporary variable, may have unexpected values<br>currently only used in old pause menu, future state unknown|
|026|Attack(Item)|Yes|Attack stat of the equipped weapon|
|027|Defense(Item)|Yes|Defense stat of the equipped armor|
|028|EXP|Yes|Player's current EXP|
|029|EXP to next level|Yes|Stores the necessary EXP to get to the next level|
|030|Attack(Base)|Yes|Player's base attack stat (based on level)|
|031|Defense(Base)|Yes|Player's base defense stat (based on level)|
|032|Inventory Slot (temp)|TBR|Prev. used for interactions with the Inventory system<br>To be replaced with plugin|
|033|Inventory Type (temp)|TBR|Prev. used for interactions with the Inventory system<br>To be replaced with plugin|
|034|Inventory_1|Yes|Array to store player inventory, 2 items per variable|
|035|Inventory_2|Yes|---|
|036|Inventory_3|Yes|---|
|037|Inventory_4|Yes|end of inventory array|
|038|ItemID|TBR|Prev. used for interactions with the Inventory system<br>To be replaced with plugin|
|039|TextX|TBR|Can be replaced with stack values or VAR_TEMP_1/2
|040|TextY|TBR|Can be replaced with stack values or VAR_TEMP_1/2
|041|EquippedItems|Yes|Used to store the player's currently equipped items|
|042|Invincible|TBR|Used to count down invincibility frames during battle<br>To be removed during battle system rewrite|
|043|ActState|TBR|Used to store the current battles act state, used differently for every battle<br>To be removed during battle system rewrite|
|044|BattleDialogueID|TBR|Stores ID of flavour text to be used on player's turn<br>To be removed during battle system rewrite|
|045|Defense(Enemy)|TBR|Stores Enemy's defense<br>To be removed during battle system rewrite|