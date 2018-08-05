#### Syntax

    multi_map.get_absolute_y(y [, layer])

#### Parameters
|Parameter|Type|Description|
|---------|----|-----------|
|y|float|The offset Y coordinate to convert to an absolute one|
|layer|integer|Optional, the layer for which to get the absolute Y coordinate. If nil, [[multi_map.current_layer]] will be used|

#### Description
Converts an offset Y within a specified or the current layer to a world absolute one.

#### Example

    local y = multi_map.get_absolute_y(offset_minp.y)

Converts an offset Y coordinate as passed to a map generator plugin back to an absolute one (i.e. back to `minp.y`) by using the current layer that is being map generated.
#### Notes
* If no layer is passed, then the [[multi_map.current_layer]] is used to do the calculation. This scenario is only useful for map generation obviously