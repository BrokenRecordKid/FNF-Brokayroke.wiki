While developing the source code for Broken Record Kid’s Karaoke Night, certain files and folders were moved around, for many reasons, including convenience, organization, and just so that things don’t look too spread out.

Because of that, a lot of mods which use Psych Engine may need to be reformatted in order to function correctly on Broken Record Kid’s Karaoke Night. (sorry.)

These changes will be listed down below:

## 1. Menu Assets

Original Psych Engine:
Menus and their assets are spread out across several folders, and certain assets are featured outside of a folder. 
images/mainmenu/
images/gfDanceTitle.json

Broken Record Kid’s Karaoke Night:
Menus and their assets are placed in one big folder (menus) and then organized into several other folders based on their location and purpose in the game.
images/menus/mainmenu/
images/menus/title/title.json

## 2. Story Menu Characters, Titles, and Difficulties

Original Psych Engine:
Menu Characters are placed in their respective folder, Week Titles are placed in the “storymenu” folder, and Difficulty assets are placed in “menudifficulties”.
images/menucharacters/bf.json
images/storymenu/week1.png
images/menudifficulties/hard.png

Broken Record Kid’s Karaoke Night:
All of the story menu assets are placed in the master Story Menu folder (menus/storymenu) and then categorized from there, albeit with some directory name changes.
images/menus/storymenu/props/bf.json
images/menus/storymenu/titles/week1.png
images/menus/storymenu/difficulties/hard.png

Keep in mind that Menu Backgrounds aren’t used in Broken Record Kid’s Karaoke Night, since the Story Menu here uses an animated fire background. (Sorry again!) 

## 3. Health-Bar and Time-Bar Assets

Health-Bar assets and Time-Bar assets are in the master images folder.
images/healthBar.png
images/timeBar.png

Broken Record Kid’s Karaoke Night:
Health-Bar and Time-Bar assets are stored in a “bars” folder, due to the ability to customize them. (Like Psych Engine DS)

The default assets also have a postfix. (-Default)
images/bars/healthBar-Default.png
images/bars/timeBar-Default.png

Hopefully, this section of the wiki is able to help with the confusion surrounding certain assets. Sorry again for the inconvenience!