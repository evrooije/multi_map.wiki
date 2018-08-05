### Contents
* [Function Signature](https://github.com/evrooije/multi_map/wiki/Map-Generator-Plugins#function-signature)
  * [Overall Syntax and Parameters](https://github.com/evrooije/multi_map/wiki/Map-Generator-Plugins#overall-syntax-and-parameters)
  * [Voxel Manipulator Data](https://github.com/evrooije/multi_map/wiki/Map-Generator-Plugins#voxel-manipulator-data)
  * [Offset Positions](https://github.com/evrooije/multi_map/wiki/Map-Generator-Plugins#offset-positions)
  * [Parameters](https://github.com/evrooije/multi_map/wiki/Map-Generator-Plugins#parameters)
* [Function Facilities and Structure](https://github.com/evrooije/multi_map/wiki/Map-Generator-Plugins#function-facilities-and-structure)
  * [Global Noises](https://github.com/evrooije/multi_map/wiki/Map-Generator-Plugins#global-noises)
  * [Populating the Voxel Manipulator Data](https://github.com/evrooije/multi_map/wiki/Map-Generator-Plugins#populating-the-voxel-manipulator-data)
  * [Multi Map Simple Singlenode Terrain Generator](https://github.com/evrooije/multi_map/wiki/Map-Generator-Plugins#multi-map-simple-singlenode-terrain-generator)
* [Porting Mapgens to Multi Map](https://github.com/evrooije/multi_map/wiki/Map-Generator-Plugins#porting-mapgens-to-multi-map)
  * [Overview of Porting](https://github.com/evrooije/multi_map/wiki/Map-Generator-Plugins#overview-of-porting)
  * [Mapgen Porting Example](https://github.com/evrooije/multi_map/wiki/Map-Generator-Plugins#mapgen-porting-example)
  * [Convert Local Settings and Constants to Params](https://github.com/evrooije/multi_map/wiki/Map-Generator-Plugins#convert-local-settings-and-constants-to-params)
  * [Convert Local Noises to Global Noises](https://github.com/evrooije/multi_map/wiki/Map-Generator-Plugins#convert-local-noises-to-global-noises)
  * [Change the Callback Registration into a Function Definition](https://github.com/evrooije/multi_map/wiki/Map-Generator-Plugins#change-the-callback-registration-into-a-function-definition)
  * [Remove Voxel Manipulator Retrieval and Calls](https://github.com/evrooije/multi_map/wiki/Map-Generator-Plugins#remove-voxel-manipulator-retrieval-and-calls)
  * [Introduce Offset Y](https://github.com/evrooije/multi_map/wiki/Map-Generator-Plugins#introduce-offset-y)

### Function Signature
#### Overall Syntax and Parameters
    function f(current_layer, vm, area, vm_data, minp, maxp,
               offset_minp, offset_maxp [, params])

|Parameter|Type|Description|
|---|---|---|
|current_layer|integer|The current layer that is being generated|
|vm|VoxelManip|The voxel manipulator|
|area|VoxelArea|The voxel area that is currently being generated|
|vm_data|integer[]|The voxel data|
|minp|vector3d|The minimum position of the area|
|maxp|vector3d|The maximum position of the area|
|offset_minp|vector3d|The minimum position of the area, with the Y coordinate relative to the current layer's Y centerpoint|
|offset_minp|vector3d|The maximum position of the area, with the Y coordinate relative to the current layer's Y centerpoint|
|params|   |Optional paramaters, as passed during the [[multi_map.register_generator]] or [[multi_map.register_fallback_generator]] call|

As can be seen, many of the function's arguments will provide you with the basics needed to do map generation. The framework initializes such things as the voxel manipulator, the area, the positions, etc. only once and passes them to all the generators in the chain. This way, map generators do not have to bother getting the voxel manipulator or setting the positions.
#### Voxel Manipulator Data
The `vm_data` which is to contain the content ID's of the nodes you want to place is passed to the function. This is done as there could be multiple generators in the chain that will have to work on the same data. E.g. one generator will generate stone terrian by setting certain elements in the content ID array to stone. The next generator could carve out some caves by setting air in the array. Yet another will then test the array for flat areas in order to place buildings or other structures, which are then again written to the `vm_data` array. As such, it is essential to understand that the voxel manipulator data array is created once and that you should understand that it could potentially already contain data (so you may need to test for `ignore` nodes before writing).

You should never set the `vm_data` to a new array and write this array to the voxel manipulator, as that will be completely useless. The `vm_data` reference in the framework is the one that will be used in a final call to set the voxel manipulators data. This will overwrite any data that you had put in your own (local) array.
#### Offset Positions
Besides getting the absolute minimum and maximum position of the mapchunk that is being generated, you will also be given an offset minimum and maximum, where the Y is set to a coordinate relative to the current layer's Y centerpoint, i.e. the layer's water level. You can use this to perform height map calculations relative to the current layer when looping from `offset_minp.y` to `offset_maxp.y`. You can test whether this offset Y is smaller than your terrain map value at that XZ position (e.g. a hill 100 nodes above water level) and generate stone.

Now when you move up one layer, the absolute Y coordinates will change. But the offset Y coordinates will again be relative to the next layer's centerpoint. You can reuse the exact same logic (e.g. if offset Y < 100 nodes high hill then generate stone) by using the offset positions. This way you do not need to recalculate the noises or the absolute Y into relative Y values yourself. It is all done by the framework and you can just code away your terrain height logic as if you were creating a normal map generator.

You must however understand when to use the offset/ relative position (`offset_minp` and `offset_maxp`) and when to use the absolute one (`minp` and `maxp`). You use the offset ones whenever you think about terrain relative to the "water level" or the center of the layer. This applies to 2D terrain maps with values containing elevation, 2D vegetation maps, etc. When using global 2D maps, you will have reseeded noises for each layer, so repetition of noise values is avoided.

Whenever you use a 3D map, you should use the absolute Y value to get the noise value in order to avoid repetition of the 3D noise in each layer. Especially global 3D noise is not reseeded per layer but truly global. If you were to use the offset value, you would retrieve the same Y value for the 3D noise again and again, which would result in the repetition of noise values. For any other case where you would not care about noise values (or any other values) relative to a layer's center point, you can use the absolute positions instead of the relative ones.
#### Parameters
During the registration of the map generator, you can pass some initialization time parameters. These can be anything, e.g. tables, primitive values or even functions. What is done with these parameters is fully determined by the map generator itself. To give an example, the simple generator allows you to pass a table with two variables, one for the node to generate and one for the height of the singlenode terrain (from mmgen_simple.lua):

    if params and type(params) == "table" then
        if params.nodetype then nodetype = params.nodetype end
        if params.height then height = params.height end
    end

As can be seen, the generator checks whether the params argument passed to it is a table and if so it will try to read nodetype and height from the table. During initialization, you can specify:

    multi_map.register_generator(0, mmgen_simple.generate)
    multi_map.register_generator(1, mmgen_simple.generate,
                                 { height = 1 })
    multi_map.register_generator(2, mmgen_simple.generate,
                                 { nodetype = "default:sandstone", height = -1 })

Now whenever layer 0 is generated, no parameters are passed. When layer 1 is generated, the height is set to one mapchunk. When layer 2 is generated, both the node and height are specified and passed to the generator, setting the singlenode to sand stone and the height to one mapchunk below 0.

Concluding, the `params` you pass to a layer's generator registration call are the params pushed by the framework to the generator when that layer is being generated. Also, when you work with params in your generator, make sure you test for it's existence (`if params then`) before use.
### Function Facilities and Structure
#### Global Noises
Instead of initializing your own noises locally within the map generator, you can opt for using a global noise. The advantage of using global noises is that especially for 2D noises you will be provided with a memory efficient means to support per layer unique noises. This means you can use the following code in your generator:

    local height_map_2dmap =
        multi_map.get_global_2dmap_flat("height_map", chulenxz, minposxz)

You do not need to specify a layer to use (as multi_map will internally determine that the current layer must be used). During the registration of the global map, multi_map will uniquely seed each layer's noise params. During map generation the noise and noise map of that layer is created and cached for the remainder of the `on_generated` call. The map generator or completely oblivious to the fact that a different noise is provided per layer, the code is layer agnostic and no layer specific calculations need to be done within the map generator to generate terrain. You only need to think about when to use offset positions or absolute positions when indexing the noise map.
#### Populating the Voxel Manipulator Data
To populate the `vm_data` using the aforementioned global 2D noise called "height_map", you can use the following bare bone z, y, x loops:

    local nixyz = 1
    local nixz = 1
    
    for z = minp.z, maxp.z do
        local oy = offset_minp.y
        for y = minp.y, maxp.y do
            local vi = area:index(minp.x, y, z)
            for x = minp.x, maxp.x do
                local height = height_map_2dmap[nixz]
    
                if oy <= height then
                    vm_data[vi] = multi_map.node["default:stone"]
                elseif oy <= 0 then
                    vm_data[vi] = multi_map.node["default:water_source"]
                end
    
                nixyz = nixyz + 1
                nixz = nixz + 1
                vi = vi + 1
            end
            nixz = nixz - sidelen
            oy = oy + 1
        end
        nixz = nixz + sidelen
    end

Notice how similar this loop looks like a normal map generation loop. Also, as you can see, the offset Y (`oy`) is used instead of the absolute Y to test whether to generate the stone terrain. This is one deviation from normal map generation logic that you need to consider. In the above example, when you want to index a 3D noise maps, make sure you use `nixyz` to index the noise map instead.
#### Multi Map Simple Singlenode Terrain Generator
Let's have a look at the simple generator, after which I will explain a little bit how it works and then point out some things you need to keep in mind:

    mmgen_simple = {}
    
    function mmgen_simple.generate(current_layer, vm, area, vm_data,
                                   minp, maxp, offset_minp, offset_maxp, params)
    
        local nodetype = "default:stone"
        local height = 0
    
        if params and type(params) == "table" then
            if params.nodetype then nodetype = params.nodetype end
            if params.height then height = params.height end
        end
    
        local c_ground = multi_map.node[nodetype]
    
        if offset_minp.y >= height then
            multi_map.generate_singlenode_chunk(minp, maxp, area, vm_data,
                                                multi_map.node["air"])
        else
            multi_map.generate_singlenode_chunk(minp, maxp, area, vm_data,
                                                c_ground)
        end
    
    end

This simple generator does not have a loop to populate the "terrain". It uses multi_map's [[multi_map.generate_singlenode_chunk]] utility function to generate singlenode mapchunks. When you create map generator plugins for multi_map you would nomrally have a loop and use noises to determine the terrain shape, just like with normal map generators.

The voxel manipulator data, `vm_data`, is passed to this utility function and filled there accordingly. The `params` are parsed and the node to populate the chunk with and the height are retrieved from the params table if available. The content ID is retrieved from [[multi_map.node]], a utility table that caches previously retrieved content ID's and is a tad bit easier to use (i.e. spell) than `minetest.get_content_id`.

The offset Y position, `offset_minp.y`, is used to determine whether we are at the height at which we want to generate the singlenode chunks.

One more very important (and hopefully also very noticeable) thing is the absence of any calls to the voxel manipulator, e.g. there is no `vm:set_data(vm_data)`, there is no `vm:calc_lighting()`, there is no `vm:write_to_map()` and there is no `vm:update_liquids()`. This is done by multi_map, and it is best left to multi_map unless you deem it absolutely necessary (and even then, you may run into issues due to the map being written at the very end of the `on_generated` call anyways).

As stated before, the voxel manipulator data is passed around to various generators in the chain. Only when all generators are done should the data be written to the voxel manipulator, which is done by multi_map. But there are other concerns as well. When you have multiple layers with an overworld and underground, ensuring correct lighting is also a concern taken care of by the framework. As such, do not worry too much about the calls to the voxel manipulator, you can safely leave them out and your code will look much cleaner without them as well.
### Porting Mapgens to Multi Map
#### Overview of Porting
When porting an existing map generator to multi_map, you generally have to follow these steps:

* Replace the `minetest.register_on_generated` call with the multi_map map generator function signature
* Remove the retrieval of the voxel manipulator, area, voxel manipulator data. Please note, possibly your version uses `data` instead of `vm_data`. If so, just replace the `vm_data` with `data` in the function's signature
* Consider testing if data has already been written to the voxel manipulator data array or not by testing whether the element you are about to write is `ignore`. Skip if it is not. E.g. if you place buildings, you might want to test existing data in order for the original data not to be overwritten. When you generate an underground lava lake in a large cave realm, this might be a less relevant test to perform.
* Remove the calls to write the data to the voxel manipulator, i.e. remove `vm:set_data`, `vm:calc_lighting`, `vm:write_to_map`, `vm:update_liquids` calls
* Optional but highly recommended, change any local noises you have into global ones. Not doing so could lead to out of memory errors on LuaJIT
* Introduce the offset Y positions where needed
  * Are you using 2D noises solely, you can replace `minp.y` and `maxp.y` with `offset_minp.y` and `offset_maxp.y` in e.g. your Y loop
  * If you use both 2D and 3D noises, you best introduce a separate offset Y variable which you increase with each step in the Y loop, e.g. initialize `local oy = offset_minp.y` and then increase by 1 in the `minp.y` to `maxp.y` loop e.g. `oy = oy + 1`. This way you can reserve y for absolute Y coordinates and use that to index the 3D map, and you can use the offset/ relative Y for e.g. terrain map height testing relative to the layer's Y centerpoint
* Optionally, if you have any other settings or contants at the top of your map generator, you could consider changing them into parameters that you can pass at map generator registration time
* Optionally, you can replace calls to `minetest.get_content_id` with [[multi_map.node]]

These are pretty much the steps needed, but we will go into an example below as well to show this process hands on and in more detail.
#### Mapgen Porting Example
For the porting example we will use the levels mapgen originally devised by paramat: https://github.com/paramat/levels

The mapgen uses a 3D density gradient noise which determines whether to generate terrain or not. The big advantage of this type of terrain generation is that it supports overhangs and natural bridges in the terrain whilst avoiding having to use a combination of 2D noise for basic terrain and 3D noise for generating large blobs on top of this 2D terrain. At the same time, the mapgen creates floatlands, which is always a very nifty thing to have in order to maximize the usefulness of the Y axis!

Have a look at the original at https://github.com/paramat/levels/blob/master/init.lua and note the following:

* At the start, constants are defined. These could potentially be tuned in order to tweak the appearance of the terrain. As such, you can consider making these parameters
* It then continues to define noises. You can consider rewriting these into global noises
* Change the mapgen callback registration into a function definition
* As a normal mapgen it works around the world centerpoint instead of the layer centerpoint. As such, it uses absolute Y values for e.g. the density, the height where to place the lava, where to start floatlands, etc. We need to change this to use the offset Y (relative Y) instead of absolute vaules

#### Convert Local Settings and Constants to Params
We will support both the below settings (<snip> denotes where we have cut the code for brevity's sake) as defaults as well as params:

    local TERSCA = 96
    local TSPIKE = 1.2
    <snip>
    local UNDEROFF = -0.2
    local LUXCHA = 1 / 9 ^ 3

We leave the above settings in. At the same time, we will have params containing the above settings, e.g. the params table can contain:

    params = {
        tersca = 96,
        tspike = 1.2,
        <snip>
        underoff = -0.2,
        luxcha = 1 / 9 ^ 3
    }

In the original it e.g. states `if n_spike > TSPIKE then`. Within the generator's callback function, these parameters can be e.g. queried like this:

    function mmgen_levels.generate(current_layer, vm, area, data, minp, maxp,
                                   offset_minp, offset_maxp, params)
        if not params then params = {} end
        <snip>
        if n_spike > (params.tspike or TSPIKE) then
        <snip>
    end

#### Convert Local Noises to Global Noises
The local noise to global noise conversion can be done this way. Change the 3D local noise parameters:

    local np_terrain = {
        offset = 0,
        <snip>
        lacunarity = 2.0,
    }

Into a global noise registration and name it e.g. terrain:

    multi_map.register_global_3dmap("terrain", {
        offset = 0,
        <snip>
        lacunarity = 2.0,
    })

And change the 2D noise parameters:

    local np_spike = {
        offset = 0,
        <snip>
        flags = "noeased"
    }

Into a global 2D noise:

    multi_map.register_global_2dmap("spike", {
        offset = 0,
        <snip>
        flags = "noeased"
    })

Within the original the noises are retrieved like this:

    nobj_terrain = nobj_terrain or minetest.get_perlin_map(np_terrain, chulens3d)
    nobj_spike = nobj_spike or minetest.get_perlin_map(np_spike, chulens2d)
    
    local nvals_terrain = nobj_terrain:get3dMap_flat(minpos3d)
    local nvals_spike = nobj_spike:get2dMap_flat(minpos2d)

This can be replaced with the following:

    local nvals_terrain = get_global_3dmap_flat("terrain", chulens3d, minpos3d)
    local nvals_spike = multi_map.get_global_2dmap_flat("spike", chulens2d, minpos2d)

#### Change the Callback Registration into a Function Definition
Where it says:

    minetest.register_on_generated(function(minp, maxp, seed)

You need to change this callback registration into a normal function with the following signature:

    mmgen_levels = {}
    <snip>
    function mmgen_levels.generate(current_layer, vm, area, data, minp, maxp,
                                   offset_minp, offset_maxp, params)

You place the `mmgen_levels` table definition at the very beginning of the code, in order to define a function in that table. It can then later be used to uniquely reference the function to use for the multi_map generator plugin registration (e.g. in case you have multiple map generators that all have a function named `generate`).

We then define a `generate` function in the `mmgen_levels` table using the standard multi_map generator plugin function signature. There is one minor deviation, which is the use of `data` instead of `vm_data`. This is easier as the original mapgen uses `data`. So to avoid having to replace all occurences of `data` with `vm_data` we just change the name of the argument in the signature instead.
#### Remove Voxel Manipulator Retrieval and Calls
Bluntly remove the following lines:

    local vm, emin, emax = minetest.get_mapgen_object("voxelmanip")
    local area = VoxelArea:new{MinEdge=emin, MaxEdge=emax}
    local data = vm:get_data()
    <snip>
    vm:set_data(data)
    vm:calc_lighting()
    vm:write_to_map(data)
    vm:update_liquids()

The voxel manipulator, area and data are pushed into the function by multi_map. The framework also takes care of writing the data back.
#### Introduce Offset Y
We can leave the loops mostly intact as we will index 3D noises and can use the absolute Y for that. We want to introduce a relative Y which we can initialize with the offset Y passed to the function, like this:

    local ni3d = 1
    local ni2d = 1
    local stable = {}
    local under = {}
    for z = z0, z1 do
        for x = x0, x1 do
            local si = x - x0 + 1
            stable[si] = 0
        end
    
        local relative_y = oy0 - 16
    
        for y = y0 - 16, y1 + 1 do
            <snip>

Where the indexes are incremented, we increment the `relative_y` as well in the `minp.y` to `maxp.y` loop:

                <snip>
                ni3d = ni3d + 1
                ni2d = ni2d + 1
                vi = vi + 1
            end
            ni2d = ni2d - sidelen
            relative_y = relative_y + 1
        end
        ni2d = ni2d + sidelen
    end

At certain places absolute Y is used, these must be replaced with relative Y. E.g.:

    local grad = YSURFCEN / TERSCA + spikeoff

Must be replaced with:

    local grad = (YSURFCEN - relative_y) / TERSCA + spikeoff

Then the following:

    if relative_y > YSURFMAX then
        grad = math.max(
            -FLOATFAC * math.abs(math.cos(YSURFMAX * floatper)),
               grad
        )
    elseif relative_y < YSURFMIN then
        grad = math.min(
            UNDERFAC * YUNDERCEN ^ 2 + UNDEROFF,
            grad
        )
    end

Into:

    if relative_y > YSURFMAX then
        grad = math.max(
            -FLOATFAC * math.abs(math.cos((relative_y - YSURFMAX) * floatper)),
               grad
        )
    elseif relative_y < YSURFMIN then
        grad = math.min(
            UNDERFAC * (relative_y - YUNDERCEN) ^ 2 + UNDEROFF,
            grad
        )
    end

Etc., etc., etc. At every point where an absolute Y value is used in the original (the `y` from the `minp.y` to `maxp.y` loop), you need to consider whether the relative Y must be used in the multi_map compatible version. Compare the original levels code at https://github.com/paramat/levels/blob/master/init.lua with the end result here https://github.com/evrooije/multi_map/blob/master/multi_map_generators/mmgen_levels.lua to see all the differences between a normal map generator and one that works within the multi_map framework.

All in all, the code is very similar except where you either choose to or need to use multi_map constructs. In most cases porting a map generator to a multi_map compatible map generator plugin should be pretty straightforward.