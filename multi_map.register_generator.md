#### Syntax

    multi_map.register_generator([position,] generator [, arguments])

#### Parameters
|Parameter|Type|Description|
|---|---|---|
|position|integer|Optional layer number for which this generator will be called. If nil, the generator will be registered for all layers in the world|
|generator|function|The function to call. See below and [[Map Generator Plugins]] for more information on the signature of the function|
|arguments|   |Optional argument(s) to pass to the map generator function. This can be anything (table, primitive, even another function) depending on what the map generator function does with it internally|

#### Description
This function adds a map generator to a layer's chain of map generator. This is one of the most essential functions within this mod, as the map generators are called by the framework to generate the terrain of the layer. The map generator must have a function with a defined signature (set of arguments), and this function must be passed as the `generator` argument.

Multiple calls to this function for the same layer are allowed, with each call appending a generator to a chain. When the mapgen on_generate callback of multi_map is called, it determines the layer and for that layer it will call the registered function of each map generator in the order in which they were registered.

#### Example

    multi_map.register_generator(0, mmgen_simple.generate,
                                 { nodetype = "default:sandstone", height = 1 })
    multi_map.register_generator(0, my_mmgen_caves.generate_terrain)

Registers the simple map generator for layer 0 passing sandstone as the singlenode to use for the terrain and a height of 1 mapchunk above the Y centerpoint as the Y position where to start generating the singlenode chunks. After this, a second generator is appended to the chain of a fictuous `my_mmgen_caves.terrain` function.
#### Notes
* See also [[Map Generator Plugins]] for a more detailed description on map generator functions, their arguments, etc.
