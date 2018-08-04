#### Syntax

    multi_map.generate_singlenode_chunk(minp, maxp, area,
                                        vm_data, content_id)

#### Parameters
|Parameter|Type|Description|
|---------|----|-----------|
|minp|vector3d|The minimum position where to start filling with the specified content/ node|
|maxp|vector3d|The maximum position where to finish filling with the specified content/ node|
|area|VoxelArea|The current voxel manipulator area|
|vm_data|integer[]|The voxel data array to fill with the specified content/ node|
|content_id|integer|The content ID (a.k.a. the type of node) to write to the array|

#### Description
Fill a mapchunk with a single type of node as specified by the content ID. You can pass the minp, maxp and area provided to you by the framework in the call to e.g. your map generator plugin. If you want to do this outside of the multi_map callback, make sure you retrieve a voxel manipulator, the voxel area and the positions yourself for the area that you want to fill.

#### Example

    multi_map.generate_singlenode_chunk(minp, maxp, area, vm_data,
                                        multi_map.node[multi_map.bedrock])

Generate a mapchunk consisting of 80 x 80 x 80 bedrock nodes.

#### Notes
* You can use the [[multi_map.node]] table for easy conversion of item strings to content IDs
