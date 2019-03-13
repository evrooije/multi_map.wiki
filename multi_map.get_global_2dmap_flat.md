#### Syntax

    multi_map.get_global_2dmap_flat(name, chulenxz, minposxz [, layer])

#### Parameters
|Parameter|Type|Description|
|---------|----|-----------|
|name|string|Name of the global noise for which to get the noise map|
|chulenxz|vector3d|Chunk length as 2D vector|
|minposxz|vector3d|The minimum 2D position to get the noise values of|
|layer|integer|Optional layer for which to get the noise. If nil, [[multi_map.current_layer]] will be used|

#### Description
Return the noise values for a specified 2D position from a global named 2D noise map, as registered via [[multi_map.register_global_2dmap]]. The return value is a flat array similar to the return value of `PerlinNoiseMap:get2dMap_flat(pos)`.

#### Example

    local nvals_terrain =
        multi_map.get_global_2dmap_flat("terrain", chulens2d, minpos2d)

Get the global 2D noise map called "terrain" for the layer that is currently being generated.

#### Notes
* Usually when your map generator plugin is called, the current layer is already set. As such there is no real need to pass the layer parameter
* See https://dev.minetest.net/PerlinNoiseMap