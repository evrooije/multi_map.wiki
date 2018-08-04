#### Description
This is a semi-constant containing the maximum Y of your Minetest world. Semi as you should not change this when you have a default world of 61840 x 61840 x 61840, but also semi in that you can (or even should) change it when you clamp your world size to some smaller value.
#### Example

    multi_map.map_max = 30927

Sets the world map maximum Y to the default value of 30927, which would be the maximum Y for a world that is 61840 nodes high.
#### Notes
* Set this value only when your world size is not the default size