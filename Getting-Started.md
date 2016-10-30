## What is JIvE
JIvE is an isometric game engine written in pure javascript. That means that you can download the engine and create your own isometric games to play in the browser. JIvE allows you to create your own maps, load your own images, and write your own game logic. It is built with multiplayer RTS support in mind (not there yet), so you can create a variety of games.

## Where to start
JIvE consists of a number of files. Files are divided in two categories: the game engine files and those that can be controlled by the user. These are:

### userGame.js
This is the file to put the game logic in.
### configure.js
This is used to make configurations to the game engine, load levels and images.
### index.html / style.css
These two are used to create the user interface, menus, etc..


# Initial Setup
Before doing any of the tutorials you should have downloaded the engine files or the minified file (not ready yet). Doing so you should have a skeleton "userGame.js" file, along with a slightly preconfigured "configure.js" file.