#### Syntax

    multi_map.generate_singlenode_plane(minp, maxp, area, vm_data,
                                        y, content_id)

#### Parameters
|Parameter|Type|Description|
|---------|----|-----------|
|minp|vector3d|The minimum position of the chunk in which to create the plane|
|maxp|vector3d|The maximum position of the chunk in which the create the plane|
|area|VoxelArea|The current voxel manipulator area|
|vm_data|integer[]|The voxel data array to fill with the specified content/ node|
|y|integer|The exact Y level where to place the plane|
|content_id|integer|The content ID (a.k.a. the type of node) of the plane|

#### Description
Create a single node high plane of a single type of node as specified by the content ID. You can pass the minp, maxp and area provided to you by the framework in the call to e.g. your map generator plugin. If you want to do this outside of the multi_map callback, make sure you retrieve a voxel manipulator, the voxel area and the positions yourself for the area in which you want to create the plane.

The `y` parameter is the exact height at which to generate the plane. This has to be an absolute Y value. The `minp` and `maxp` are provided in order to determine the XZ square of the plane to generate.

#### Example

    multi_map.generate_singlenode_plane(minp, maxp, area, vm_data, minp.y  + 10
                                        multi_map.node[multi_map.bedrock])

Generate a single plane of bedrock at 10 nodes above `minp.y`.

#### Notes
* You can use the [[multi_map.node]] table for easy conversion of item strings to content IDs
* The `y` parameter must be an absolute value