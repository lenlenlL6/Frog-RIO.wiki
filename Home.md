You can customize the levels to your liking, including adding traps, entities, and more. This is done using [Tiled](https://www.mapeditor.org/).


Each level has the following layers:
  + __Tile Layer__: You can build your own map with textures found at "**assets/Terrain/Terrain (16x16).png**"
  + __Player__: It is an **Object Layer**. This indicates the location where the player will be spawned, Only one **Point** is allowed.
  + __Goal__: It is an **Object Layer**. This will be the player's destination, so it should be placed close to the ground. Only one **Point** is allowed.
  + __Collider__: It is an **Object Layer**. It includes all the walls and the ground of the level. It only accepts rectangular objects, the property **canWallJump** can control whether a player can slide on it.
  + __Fruit__: It is an **Object Layer**. It includes all collectible items that can be used to increase player points, see more details at [Fruits](https://github.com/lenlenlL6/Frog-RIO/wiki/Fruits).
  + __Trap__: It is an **Object Layer**. It includes all the traps, see more details at [Traps](https://github.com/lenlenlL6/Frog-RIO/wiki/Traps).
  + __Enemy__: Ít is an **Object Layer**. Includes enemies, see more details at [Enemies](https://github.com/lenlenlL6/Frog-RIO/wiki/Enemies).