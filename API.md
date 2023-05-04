# API
## Tasks
|Name|Description|Context|
|----|-----------|-------|
|BlockArchitect_create_custom_block|Spawns a custom block into the world.|location:\<LocationTag\> item:\<ItemTag\>|
|BlockArchitect_remove_custom_block|Removes a custom block from the world.|location:\<LocationTag\>
## Events
### custom event id:blockarchitect_block_switched

Triggers: when a blockarchitect block is switched.

Contexts: 
|Context|Description|
|-------|-----------|
|<context.location>|returns the location of the block that was switched.|
|<context.switched>|returns whether the block is switched or not.|
|<context.blockarchitect_id>|returns the name of the item script.|