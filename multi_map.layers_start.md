#### Description
The absolute Y position in nodes where layer generation starts, sort of a Y starting point. Should not be set, as it is derived from the layer start ni chunks  [[multi_map.layers_start_chunk]].
#### Example

    if player:get_pos().y < multi_map.layers_start then
        player:set_pos({
            x = player:get_pos().x,
            y = multi_map.layers_start,
            z = player:get_pos().z
        })
    end

Tests whether the player's position is below where the multi_map layer generation starts and if so, teleports the player back to the layer start position.

#### Notes
* Do not set this value, unless you really know what you are doing ...
* Derived from [[multi_map.layers_start_chunk]]: `multi_map.layer_start_chunks * 80`