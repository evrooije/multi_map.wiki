#### Description
Whether to generate a mapchunk of bedrock at the bottom of a layer or not. The bedrock is an impenetrable node that cannot be pointed at and cannot be dug. This layer can be used to avoid players falling through the bottom of the world and into the layer below.

#### Example
    multi_map.generate_bedrock = true

Enable bedrock throughout the world.
#### Notes
* This is a global setting and is applied to all layers in the world. It can be overridden per layer using [[multi_map.set_layer_params]]