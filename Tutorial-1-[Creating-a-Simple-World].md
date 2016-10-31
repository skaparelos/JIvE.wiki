# Tutorial 1 - Creating a first world
In this tutorial we will load a very simple map with a menu (written in html/css). We will be able to navigate the map, select tiles, and interact with the menu.

The final result will look like this: 
https://github.com/skaparelos/JIvE/blob/master/examples/Example%201%20-%20Simple%20World/imgs/end-result.png

Let's get started:

The steps we will follow are the following:

1. Load the map

2. Load the images

3. Add event listeners

4. Add HTML/css menu

## 1. Load the map
We will load a square map, i.e. the number of tiles on each side are the same.
We constructed this map using Tiled and had it exported to a csv file named `map.csv`. (TODO tutorial)
A csv file is of the following format:
```
1,1,1,1,1
1,1,1,1,1
....
```

Since we wanted to have a 2D array, we had to add brackets at the end of each line to make it look like this:
```
[1,1,1,1,1],
[1,1,1,1,1],
....
```

In order to do this we executed the following:
```
awk '{print "["$0"],"}' map.csv
```
