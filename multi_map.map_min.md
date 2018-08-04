#### Description
This is a semi-constant containing the minimum Y of your Minetest world. Semi as you should not change this when you have a default world of 61840 x 61840 x 61840, but also semi in that you can (or even should) change it when you clamp your world size to some smaller value.
#### Example

    multi_map.map_min = -30912

Sets the world map minimum Y to the default value of -30912, which would be the minimum Y for a world that is 61840 nodes high.
#### Notes
* Set this value only when your world size is not the default size