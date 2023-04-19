## Why use Compressed Variables?

In GB Studio, a regular Variable has a size of 16 bit, and can store any integer between 32.767 and -32768.

This is all well and good, but what if a specific variable's value would never go over, let's say, 255?
The variable would still take up the whole 16 bits in memory, but only the first 8 bits would ever be used...

Or, as another example, imagine you're making an inventory system. you want to store (for every inventory slor) the ID of item, how many of them the player has, and if they're a quest item or not. That would mean 3 variables for every single inventory slot!

This seems rather wasteful, seeing as you only have 6 local variables on one actor, those can be used up quickly...

The solution: Compressed Variables!
### What are Compressed Variables?

Compressed Variables are made by splitting up 16-bit variables into multiple sections that can function as smaller variables. 

To make this easier to visualize, here's a 16-bit variable:

`00000000 00000000`

If i were to split this variable into 4 4-bit variables, it'd look like this:

`0000|0000|0000|0000`

Each one of these 4-bit variables can store a value between 0 and 15, or -8 and 7 when using a signed integer.

Page early WIP