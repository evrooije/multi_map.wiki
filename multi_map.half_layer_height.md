#### Description
The layer height divided by two in nodes. Should not be set, as it is derived from the layer height  [[multi_map.layer_height]] which in turn is also derived.
#### Example

    local layer = multi_map.get_layer(player:get_pos().y)
    if multi_map.get_offset_y(player:get_pos().y, layer) >
       multi_map.half_layer_height / 2
    then
        my_skybox_mod.set_space_skybox(player)
    end

Tests whether the player's relative position is 1/4 of the layer height (1/2 half layer height) nodes and if so calls a (fictitious) function to set the player's skybox to a space skybox.

#### Notes
* Do not set this value, unless you really know what you are doing ...
* Derived from [[multi_map.layer_height]]: `multi_map.layer_height / 2`