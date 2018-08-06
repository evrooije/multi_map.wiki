#### Syntax

    multi_map.get_linked_layer(layer, edge)

#### Parameters
|Parameter|Type|Description|
|---------|----|-----------|
|layer|integer|The source layer|
|edge|multi_map.world_edge (integer)|The world edge to query for the target layer|

#### Description
From a source layer, get the target layer on the specified edge.

#### Example

    multi_map.register_linked_layer(19, multi_map.world_edge.POSITIVE_X,
                                    20, true)
    
    local layer =
        multi_map.get_linked_layer(20, multi_map.world_edge.NEGATIVE_X)

Links layer 19 with 20 on the positive X edge. It then retrieves the linked layer for layer 20 on the negative X edge, which is of course 19.

#### Notes
* You can use the constants in [[multi_map.world_edge]] to easily specify the edge parameter in the call to this function
