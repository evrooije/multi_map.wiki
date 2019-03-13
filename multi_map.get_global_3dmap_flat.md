#### Syntax

    multi_map.get_global_3dmap_flat(name, chulenxyz, minposxyz)

#### Parameters
|Parameter|Type|Description|
|---------|----|-----------|
|name|string|Name of the global noise for which to get the noise map|
|chulenxyz|vector3d|Chunk length as 3D vector|
|minposxyz|vector3d|The minimum 3D position to get the noise values of|

#### Description
Return the noise values for a specified 3D position from a global named 3D noise map, as registered via [[multi_map.register_global_3dmap]]. The return value is a flat array similar to the return value of `PerlinNoiseMap:get3dMap_flat(pos)`.

#### Example

    local nvals_terrain =
        multi_map.get_global_3dmap_flat("terrain", chulens3d, minpos3d)

Get the global 3D noise map called "terrain".

#### Notes
* Since 3D noise maps change over different Y values, there is no need to specify a layer nor will it use the [[multi_map.current_layer]] value when retrieving the noise map
* See https://dev.minetest.net/PerlinNoiseMap