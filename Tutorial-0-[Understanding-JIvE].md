In this tutorial we will explain how to use JIvE and the role of the two files that you as a user need to deal with: "configure.js" and "userGame.js".

## configure.js

The configure.js file contains all sorts of settings for the engine (JIvE). Inside it you may configure the desired FPS, the camera scrolling speed, which keys to press to scroll the camera, etc. Although most of the settings are pretty straight forward to understand and edit, in this tutorial we will go through them to make sure we are on the same page.

### Game Settings
TODO

### Camera Settings
TODO

### Tile Settings
TODO

### Image Settings
Here you can place the images that you want to load in the game.
You can load both individual images and tilesets. You can also assign them nicknames to be able to access them easier.
e.g. to load individual images you might do it like this:

```
const g_selector_images = {
	"selector" : "selector.png",
	"non-selector" : "non_selector.png"
}
```

To load a spritesheet you may do it like this:

```
// a tileset nicknamed "fist_tileset"
const g_basic_tilesets = {
	"first_tileset" :  "tileset.png"
}

// set the locations of the various frames within the tileset
// [x, y, width, height, anchorX, anchorY] (anchorX, anchorY are used for animation)
const g_first_tileset_frames = {
	"red-house" : [0, 0, 128, 110, 0, 0],
	"green-house" : [128, 0, 128, 110, 0, 0],
	"blue-house" : [256, 0, 128, 110, 0, 0],
	"2" : [0, 110, 128, 64, 0, 0],
	"1" : [128, 110, 128, 64, 0, 0]	
}
```

The example code loads the following spritesheet:
![spritesheet](https://github.com/skaparelos/JIvE/blob/master/examples/Example%201%20-%20Simple%20World/imgs/tileset.png)

### Building Settings
TODO

### Map Settings
Maps work in a layered fashion. TODO