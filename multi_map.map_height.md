#### Description
This is a semi-constant containing the absolute height of your Minetest world. Semi as you should not change this when you have a default world of 61840 x 61840 x 61840, but also semi in that you can (or even should) change it when you clamp your world size to some smaller value.
#### Example

    multi_map.map_height = 61840

Sets the world map height to the default value of 61840.
#### Notes
* Set this value only when your world size is not the default size