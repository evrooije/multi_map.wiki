#### Syntax

    multi_map.set_current_layer(y)

#### Parameters
|Parameter|Type|Description|
|---------|----|-----------|
|y|float|Set the current layer to be processed internally by multi_map based on the absolute Y coordinate|

#### Description
Sets the current layer that is being processed by the multi_map `on_generated` callback. The very first statement in the multi_map `on_generated` function is to set the layer based on the `minp.y`. After that, all layer dependent code can run.

#### Example

    multi_map.set_current_layer(minp.y)

Sets the current layer to be processed for the given `minp.y` that was passed to the map generator.

#### Notes
* This function does not return the value that was set. You can query [[multi_map.current_layer]] after the call to this function
* Great care must be taken setting this from outside the multi_map framework especially when the map generator is running. Map generator plugins or other mods should not call this function. You should never need or not even consider calling this function except when there is a very good reason such as an extension of or overriding parts of the multi_map framework itself
