# Creating character
## Folder Setup
So to add a character in FNF, it has to be in a folder. So we are gonna make one.

First create a folder in `assets/Images/Characters`. You can name it anything.
### Assets
Get your spritesheet and XML file and add it to your folder and rename the character files `character.png` and `character.xml`.

Create a file in your folder called `offset.json` and add this to your folder.

`{"offset": [[[-26, 0], [-26, 0], [-20, 0], [-20, 0], [-20, 0], [-20, 0], [-20, 0], [-20, 0], [-20, 0], [-20, 0], [-20, 0], [-20, 0], [-20, 0], [-20, 0], [-20, 0]], [[2, -7], [2, -7], [2, -6], [2, -6], [2, -6], [2, -6], [2, -6], [2, -6], [2, -6], [2, -6], [2, -6], [2, -6], [2, -6], [2, -6], [2, -6], [2, -6], [2, -6], [2, -6], [2, -6], [2, -6], [2, -6], [2, -6], [2, -6], [2, -6], [2, -6], [2, -6], [2, -6], [2, -6], [2, -6], [2, -6]], [[19, 4], [19, 4], [17, 4], [17, 4], [17, 4], [17, 4], [17, 4], [17, 4], [17, 4], [17, 4], [17, 4], [17, 4], [17, 4], [17, 4], [17, 4]], [[37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5], [37, -5]], [[0, 0], [0, 0], [0, 0], [0, 0], [2, 0], [2, 0], [2, 0], [2, 0], [2, 0], [2, 0], [2, 0], [2, 0], [2, 0], [2, 0]]]}`

Edit this if you have to.

It is optional to add a file called `characterData.json` in your folder and add this.

`{"dont_flip": "True", "texture_direction": "Left"}`

Keep the `texture_direction` if you are using it for the player and the spritesheet is facing right.

Or else delete it.