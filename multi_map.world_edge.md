#### Description
A table with constants for the world edges.

|Constant|Value|
|---|---|
|NEGATIVE_X|1|
|POSITIVE_X|2|
|NEGATIVE_Z|3|
|POSITIVE_X|4|

#### Example

    if multi_map.get_which_world_edge({ x = minp.x, y = minp.y }) ==
       multi_map.world_edge.NEGATIVE_Z
    then
        print("We are close to the negative Z world edge!")
    end

Prints a message when we are within -240 nodes from the negative Z edge.

#### Notes
* The 2D position vector must use X and Y instead of X and Z
