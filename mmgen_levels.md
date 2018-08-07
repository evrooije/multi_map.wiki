#### Syntax

    mmgen_levels.generate

#### Description
This is paramat's levels map generator ported to the multi_map framework. Besides it being pointed out by paramat as an example of a map generator that could potentially work well for a layered world, it has proven to be extremely easy to port to multi_map. In addition, it uses very few noises to generate the terrain and is quite efficient while resulting in a very nice terrain.

The map generator creates the base terrain around the water level, floatlands and large underground lava caves with a lava lake. There are no biomes, plants or trees. Only one ore (lux ore) is placed randomly in the world. It is a great map generator for testing but also a good basis to extend and build other map generator plugins on. Hence its inclusion.

#### Plugin Parameters
|Parameter|Type|Description|
|---------|----|-----------|
|tersca|integer|Terrain scale (?)|
|tspike|float|Spike (?)|
|spikeamp|integer|Spike amplitude (?)|
|tstone|float|Stone (?)|
|stable|integer(?)|When terrain is considered stale (?)|
|floatper|integer|Level where floatlands start|
|floatfac|integer|Change of floatlands being stable (?)|
|floatoff|float|Unused|
|ysurfmax|integer|Maximum heigh of the surface|
|ysand|integer|Height of the sand beaches|
|ywater|integer|Water level|
|ysurfcen|integer|Base level of the surface|
|ysurfmin|integer|Minimum level of the surface|
|yundercen|integer|Depth of the underground lava cave|
|ylava|integer|Level of the underground lava lake|
|underfac|float|Change of cave terrain being stable (?)|
|underoff|float|(?)|
|luxcha|float|Change of lux ore being generated|

#### Noises
|Noise|Type|Description|
|-----|----|-----------|
|terrain|3D|The 3D terrain map|
|spike|2D|Spike map to further detail the terrain|

#### Example

    multi_map.register_generator(0, mmgen_levels.generate)
    multi_map.register_generator(1, mmgen_levels.generate,
        {
            ysurfmax = 300,
            floatper = 350,
            undercen = -300,
            ylava = -316,
        }
    )

First registeres a layer using the levels plugin with all the default settings. Then registers a layer which has a higher maximum surface, floatlands that start at lower elevation, caves closer to the surface and the lava lake moved accordingly.

#### Notes
* The original levels map generator from paramat can be found here: https://github.com/paramat/levels
