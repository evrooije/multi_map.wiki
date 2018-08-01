#### Syntax

    multi_map.set_layer_params(layer, layer_params)

#### Parameters
|Parameter|Type|Description|
|---------|----|-----------|
|layer|integer|The layer number of the layer to configure|
|layer_params|table|The layer specific configuration|

#### Description
This function allows you to set a layer specific configuration such as the name of the layer but also settings overrides the global configuration. The latter can be used to e.g. merge layers by removing the bedrock and skyrock between these layers, continuing and underground world by adding a shadow caster above the layer's Y centerpoint, etc. The layer_params is a table that can contain the following settings:

|Variable|Type|Description|
|--------|----|-----------|
|name|string|Layer name, to be displayed in the HUD|
|generate_bedrock|boolean|Whether to generate bedrock at the bottom of this layer|
|bedrock_generator|function|A custom function to be called when generating bedrock instead of the builtin one|
|generate_skyrock|boolean|Whether to generate skyrock at the top of this layer|
|skyrock_generator|function|A custom function to be called when generating skyrock instead of the builtin one|
|generate_shadow_caster|boolean|Whether to generate a shadow caster at all levels in the layer|

#### Example
    multi_map.register_generator(0, mmgen_testauri.generate)
    multi_map.set_layer_params(0,
        {
            name = "My first layer",
            generate_bedrock = false,
            generate_skyrock = false,
        })

The above snippet registers the mmgen_testauri.generate function as the generator for layer 0. Then the layer is configured to be named "My first layer". Bedrock and skyrock are disabled, overriding the global default setting.

#### Notes
* Changing the parameters on an existing world can disrupt continuity of the mapgen, e.g. parts where there is bedrock and parts where there is none, lighting issues enabling/ disabling shadow casters, etc.
