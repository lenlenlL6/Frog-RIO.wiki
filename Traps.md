Each trap is defined differently. Currently, these are the traps that can be added to the level:

# Arrow <image src="https://i.ibb.co/j9JktdFs/ezgif-com-animated-gif-maker-8.gif" width="30">
  As an arrow trap, players who touch it will be propelled in a specific direction. Must be a **Point**.
  |Property Name|Type|Description|
  |-------------|----|-----------|
  |id|Int|It should be 1, this is the **Arrow** ID.|
  |angle|Float|The rotation angle of the Arrow in degrees, 0 will be the upward direction.|
  |strength|Float|The strength of the force.|

# Falling Platform <image src="https://i.ibb.co/MDCstr6h/ezgif-com-animated-gif-maker-9.gif" width="48">
  As a temporary platform, it will turn off and fall after a fixed period of time. Must be a **Point**.
  |Property Name|Type|Description|
  |-------------|----|-----------|
  |id|Int|It should be 2, this is the **Falling Platform** ID.|
  |delay|Float|Delay in seconds until the platform is turned off.|

# Fan <image src="https://i.ibb.co/0VhkGyn4/ezgif-com-animated-gif-maker-10.gif" width="48">
  It is a fan that will push the player upwards. Must be a **Point**.
  |Property Name|Type|Description|
  |-------------|----|-----------|
  |id|Int|It should be 3, this is the **Fan** ID.|

# Fire <image src="https://i.ibb.co/Lz15GNvt/ezgif-com-animated-gif-maker-11.gif" width="22">
  As a lighter, it will turn on and off in cycles. It must be a **Rectangle** with a size of 16x16.
  |Property Name|Type|Description|
  |-------------|----|-----------|
  |id|Int|It should be 4, this is the **Fire** ID.|
  |delay|Float|The delay in seconds between turning on and off.|

# Saw <image src="https://i.ibb.co/v62z5s2N/ezgif-com-animated-gif-maker-12.gif" width="38">
  It is a saw that moves according to a fixed cycle. It must be a **Polygon** with each vertex of the polygon being a point of the saw.
  |Property Name|Type|Description|
  |-------------|----|-----------|
  |id|Int|It should be 5, this is the **Saw** ID.|
  |delay|Float|The delay in seconds between each vertex of the polygon.|

# Spikes <image src="https://raw.githubusercontent.com/lenlenlL6/Frog-RIO/refs/heads/main/assets/Traps/Spikes/Idle.png" width="32">
  This is a standard spike trap. It must be a **Rectangle** with a size of 16x16 on the tile where you want the spikes to be placed.
  |Property Name|Type|Description|
  |-------------|----|-----------|
  |id|Int|It should be 6, this is the **Spike** ID.|

# Trampoline <image src="https://i.ibb.co/8gcHMvtv/ezgif-com-animated-gif-maker-13.gif">
  When a player steps on it, it will propel them upwards. It must be a **Point**.
  |Property Name|Type|Description|
  |-------------|----|-----------|
  |id|Int|It should be 7, this is the **Trampoline** ID.|
  |strength|Float|The strength of the force.|

# Spiked Ball <image src="https://raw.githubusercontent.com/lenlenlL6/Frog-RIO/refs/heads/main/assets/Traps/Spiked%20Ball/Spiked%20Ball.png">
  The spiked ball hanging fixedly swings periodically. It must be a **Point**.
  |Property Name|Type|Description|
  |-------------|----|-----------|
  |id|Int|It should be 8, this is the **Spiked Ball** ID.|
  |radius|Float|Radius in degrees of the circle.|
  |range|Float|The rotation range in degrees showing **Spiked Ball** will sway at most how much.|
  |delay|Float|The number of seconds each cycle needs to complete.|
  |direction|Int|The default direction of **Spiked Ball**, 1 will be the right side, -1 will be the left side.|