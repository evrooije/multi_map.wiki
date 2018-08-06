#### Syntax

    multi_map.update_hud(player)

#### Parameters
|Parameter|Type|Description|
|---------|----|-----------|
|player|Player|The player for whom to update the HUD|

#### Description
Updates the HUD for the specified player.

#### Example

    for _,player in ipairs(minetest.get_connected_players()) do
        multi_map.update_hud(player)
    end

Loops through all players and update the HUD of each player.

#### Notes
* This is called internally by a global step function. Usually you do not need to call this as it is done automatically, but just in case you would like to override behavior somehow you can use this function
