#### Syntax

    multi_map.register_fallback_generator(generator [, arguments])

#### Parameters
|Parameter|Type|Description|
|---|---|---|
|generator|function|The function to call. See below and [[Map Generator Plugins]] for more information on the signature of the function|
|arguments|   |Optional argument(s) to pass to the map generator function. This can be anything (table, primitive, even another function) depending on what the map generator function does with it internally|

#### Description
This function registers a global map generator to be used for any layer for which no generators are found. It does not support generator chaining, noise mixing/ mirroring, wrapping and layer specific configuration. It is therefore quite limited but can be used to at least have some sort of terrain generation for layers that do not have any generators set.

In the future, this facility might be extended, but for now as stated it is quite limited.

#### Example

    multi_map.register_fallback_generator(mmgen_simple.generate,
                                          { nodetype = "default:sandstone" })

Registers the simple map generator as a fallback generator and passing sandstone as the singlenode to use for the singlenode chunks.
#### Notes
* See also [[Map Generator Plugins]] for a more detailed description on map generator functions, their arguments, etc.
