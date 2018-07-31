#### Description
Whether to generate shadow caster on top of a mapchunk (maxp.y + 1) which is below the Y centerpoint. The shadow caster is a 1 node high plane consisting of airlike nodes which block the sunlight and make underground terrain, caves, dungeons, etc. dark.

#### Example
    multi_map.generate_shadow_caster = true

Enable shadow casters for all underground (below Y centerpoint) mapchunks throughout the world.
#### Notes
* This is a global setting and is applied to all layers in the world. It can be overridden per layer using [[multi_map.set_layer_params]]