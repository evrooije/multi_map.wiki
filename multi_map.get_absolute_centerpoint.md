#### Syntax

    multi_map.get_absolute_centerpoint([layer])

#### Parameters
|Parameter|Type|Description|
|---------|----|-----------|
|layer|integer|Optional, the layer for which to get the absolute Y centerpoint coordinate. If nil, [[multi_map.current_layer]] will be used|

#### Description
This function calculates the absolute Y coordinate of a layer's Y centerpoint. So basically, the offset Y of the centerpoint of any layer is zero. By calling this function it is converted to the absolute world Y coordinate.

#### Example

    local player_y = player:get_pos().y
    local layer = multi_map.get_layer(player_y)

    if player_y < multi_map.get_absolute_centerpoint(layer)
    then
        my_skybox_mod.set_underground_skybox(player)
    end

Gets the player Y position and calculates the layer the player is in based on that. It then tests whether the player's absolute Y coordinate is smaller than the absolute Y coordinate of the layer's center. If so, it calls the fictitious mod to set the skybox to an underground one, e.g. black/ darkness.

#### Notes
* If no layer is passed, then the multi_map.current_layer is used to do the calculation. This scenario is only useful for map generation obviously