Each enemy is defined differently. Currently, these are the enemies that can be added to the level:

# Angry Pig <image src="https://i.ibb.co/DfhSjRGy/ezgif-com-animated-gif-maker-14.gif">
  **Angry Pig** will move randomly. if it spots a player, it will **get angry** and start speeding up. It must be a **Point**.
  |Property Name|Type|Description|
  |-------------|----|-----------|
  |id|Int|It should be 1, this is the **Angry Pig** ID.|
  |direction|Int|This is the enemy's initial direction, 1 is right, -1 is left.

# Bat <image src="https://i.ibb.co/bgNwz0vS/ezgif-com-animated-gif-maker-15.gif">
  Initially, it will be in a sleeping state. If it detects a player below at a certain distance, it will begin chasing the player. It must be a **Point** placed below the level ceiling.
  |Property Name|Type|Description|
  |-------------|----|-----------|
  |id|Int|It should be 2, this is the **Bat** ID.|
  |height|Float|This will be the height at which **Bat** can detect the player.

# Bee <image src="https://i.ibb.co/ccLnBmZw/ezgif-com-animated-gif-maker-16.gif">
  The bee will continuously shoot projectiles at the player, it will be defeated when the player touches it (it is not necessary to jump on its head). It must be a **Point**.
  |Property Name|Type|Description|
  |-------------|----|-----------|
  |id|Int|It should be 3, this is the **Bee** ID.|
  |delay|Float|The time period in seconds between each shot.

# Blue Bird <image src=https://i.ibb.co/TDhsYPqK/ezgif-com-animated-gif-maker-17.gif>
  Flying high in a horizontal line. It must be a **Point**.
  |Property Name|Type|Description|
  |-------------|----|-----------|
  |id|Int|It should be 4, this is the **Blue Bird** ID.|
  |width|Float|The distance that **Blue Bird** will move.
  |direction|Int|The initial direction in which **Blue Bird** will move.