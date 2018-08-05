#### Syntax

    multi_map.get_offset_y(y [, layer])

#### Parameters
|Parameter|Type|Description|
|---------|----|-----------|
|y|float|Absolute Y coordinate to be converted|
|layer|integer|Optional, layer number to calculate the offset Y for. If nil, [[multi_map.current_layer]] will be used|

#### Description
Converts an absolute Y coordinate into one that is relative (offset) to the current layer or relative to the optional layer argument. The offset Y coordinate is relative to the Y centerpoint of the current layer or layer passed to the function, meaning that if it is below the Y centerpoint of the layer a negative value is returned. If it is the Y centerpoint, 0 is returned. If it is above the Y centerpoint, a positive value is returned.

#### Example

    local player_y = player:get_pos().y
    local layer = multi_map.get_layer(player_y)
    local player_offset_y =
        multi_map.get_offset_y(player_y, layer)
    
    if player_offset_y > 400 then
        my_skybox_mod.set_space_skybox(player)
    end

Gets the absolute Y coordinate and based on that the layer the player is in. It then caclulates the relative Y so that a test can be done whether the player is 400 nodes above the center of the layer. If so, the fictitious mod is called to set the space skybox.

#### Notes
* If no layer is passed, then the [[multi_map.current_layer]] is used to do the calculation. This scenario is only useful for map generation obviously
