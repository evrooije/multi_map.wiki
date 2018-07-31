#### Description
When this is set to true, you can link layers. When you approach the world border on the XZ plane of a linked layer, the terrain will be mixed with the terrain of the next layer. If you are within one mapchunk from the world border, you will be automatically teleported to the next layer.

If set to false, no layer wrapping is done at the borders.

#### Example
    multi_map.wrap_layers = true

#### Notes
* Use this in conjunction with calls to [[multi_map.register_linked_layer]] to actually link layers
* Be careful enabling/ disabling this setting in existing worlds. If you had already generated mapchunks at the border, enabling or disabling this will also enable/ disable noise mixing which changes the terrain map for newly generated mapchunks. I.e. you will have sharp edges/ transitions between old and new mapchunks along the border of the world