GB Studio has a global variable limit of 512 variables, but since we reuse basically every variable, we probably won't reach that limit. Here is a list of all the global variables used and their different uses.

***
## Progress
Used to track the player's progress through the game

For example, when the puzzle in room 05 is solved, Progress is set to "5"

***
## GameState
Previously used to track if the player is currently in a battle

Currently unused

***
## CurrentHP/MaxHP
Used to store the player's current HP / maximum HP, changes based on level

CurrentHP is set to maximum HP at save points

***
## Counter
Previously used during the enemy's turn in battles to count up every frame until an arbituary value is reached, ending the enemies turn.

current system uses a local variable instead

Currently unused

***
## NextLine
Used to store the index of the speech bubble text the enemy will say on their next turn

(speech bubble system is currently being reworked, future status unknown)

***
## Round No.
Used to store the number of battle rounds that have passed 

mostly used to cycle through dialogue

***
## MenuMain
Used to store the player's selection in the main battle menu

1 = Fight,
2 = Act,
3 = Item,
4 = Mercy

also used to calculate what sprite to use for the main fight menu

***
## MenuSub
Used to store the player's selection in the sub-menu, the menu inside the text box

For example, MenuMain = 1 and MenuSub = 1 means attacking the first enemy.