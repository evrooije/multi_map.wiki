#### Description
The layer height in nodes. Should not be set, as it is derived from the layer height in mapchunks [[multi_map.layer_height_chunks]]
#### Example

    local layer = multi_map.get_layer(player:get_pos().y)
    if multi_map.get_offset_y(player:get_pos().y, layer) >
       multi_map.layer_height - 400
    then
        my_skybox_mod.set_space_skybox(player)
    end

Tests whether the player's relative position is 400 nodes below the layer height and if so calls a (fictitious) function to set the player's skybox to a space skybox.

#### Notes
* Do not set this value, unless you really know what you are doing ...
* Derived from [[multi_map.layer_height_chunks]]: `multi_map.layer_height_chunks * 80`