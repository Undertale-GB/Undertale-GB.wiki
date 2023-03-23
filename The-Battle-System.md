## Overview

The battle system is the underlying system used to create enemy battles for this project.
It is split into two major parts: The player's turn and the enemy's turn.

## The Player's Turn

During the player's turn, the screen will look similar to this:

![Battle System 1](https://user-images.githubusercontent.com/88623347/226944051-9e09e77b-60f2-46de-be10-954fc00fea03.png)

This screen is split into 4 parts:
* The enemy
* The text box
* The HP bar
* The action menu

### The Enemy

The enemy is on the top part of the screen, and will in most cases be animated using sprites for moving body parts.

### The Text Box

The text box is made by moving the overlay to the same height as the text box, and then cutting off the bottom 16 pixels using the `_overlay_cut_scanline` variable.

Example:

![Battle System 1 1](https://user-images.githubusercontent.com/88623347/227247470-01cbc55e-12f9-448b-a5c1-c579173f3e39.png)

This makes it possible to easily write text into the textbox, and to display a menu.

For this purpose we have added 2 custom events: `Display Battle Text` and `Display Battle Menu`.

Page WIP