Since Broken Record Kid's Karaoke Night uses a different title screen, mainly inspired by Funkin' Beta, there are new/different configurations that can be done for mods!

However, unlike the base Psych Engine, the _"gfDanceTitle.json"_ isn't read, due to some hierarchal changes in the assets folder and coding differences.

If you want to add your own _.json_ for the title screen, you need to make a file called _"title.json"_, and place it in _"images/menus/title/"_. Make sure the file isn't called _"gfDanceTitle.json"_!

Here's the base _"title.json"_ for reference:
`{	`
	`"titlex": -150,`
	`"titley": 5,`
	`"titlescale": 0.5,`
	`"titlecenter": true,`
	`"startx": 140,`
	`"starty": 615,`
	`"startscale": 1,`
	`"startcenter": true,`
	`"characterx": 512,`
	`"charactery": 10,`
	`"characterscale": 0.5,`
	`"charactercenter": true,`
	`"backgroundSprite": "",`
	`"bpm": 102,`

	`"idle": false`
`}`