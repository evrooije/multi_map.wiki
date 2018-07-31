#### Description
Whether to generate two mapchunks of skyrock at the top of a layer or not. The skyrock is an impenetrable node that cannot be pointed at and cannot be dug. This layer can be used to avoid players climbing too high and seeing the bottom of the next layer (whether that is bedrock or any other node at the bottom of the layer above).

In addition, skyrock fixes the lighting by setting it to full daylight brightness. This ensures that no shadows are cast onto the world/ the player below.

#### Example
    multi_map.generate_skyrock = true

Enable skyrock throughout the world.
#### Notes
* This is a global setting and is applied to all layers in the world. It can be overridden per layer using [[multi_map.set_layer_params]]