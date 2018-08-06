#### Syntax

    mmgen_simple.generate

#### Description
The simple map generator plugin generates singlenode mapchunks up to a specified offset Y value. It can e.g. be used to create flat terrain that consists of rock from the surface all the way down to bedrock or the bottom of the layer. You can specify a height in the paramaters, which is in mapchunks. E.g. if you specify a height of 1, the terrain will extend to 1 mapchunk above the Y centerpoint. If you specify -1, it will extend to 1 maphunk below the center. You can also specify which node to use for filling the mapchunks. If you do not specify a node type, then `"default:stone"` will be used to fill the mapchunks.

It is not a very useful plugin, but could come in handy for testing, debugging but also possibly for creative servers that would like to make use of multiple layers.

#### Plugin Parameters
|Parameter|Type|Description|
|---------|----|-----------|
|nodetype|string|The type of node to use for filling up the mapchunks. If unspecified, then `"default:stone"` is used|
|height|integer|The height to which to fill the mapchunks with the specified node. Can be negative to place the flat terrain lower i.e. below the Y centerpoint|

#### Example

    multi_map.register_generator(0, mmgen_simple.generate,
                                 { nodetype = "default:sandstone" })
    multi_map.register_generator(1, mmgen_simple.generate,
                                 { height = -2 })

First, the `mmgen_simple.generate` function is registered for layer 0, and `"default:sandstone"` as the node to use for filling the mapchunks. Then layer 1 is set to `mmgen_simple.generate` using the default node type, `"default:stone"` and a height of two mapchunks below the Y centerpoint.
