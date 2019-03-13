#### Syntax

    multi_map.register_global_2dmap(name, params)

#### Parameters
|Parameter|Type|Description|
|---------|----|-----------|
|name|string|The name of the noise, so that it can later be referenced when retrieving the noise for a particular layer|
|params|table|Noisse parameters as per the Minetest standard to configure noises|

#### Description
Register a named global noise to be used for 2D noise maps, which can then be retrieved using [[multi_map.get_global_2dmap_flat]].

The noise parameters table must be structured according to the Minetest way of specifying noises. For completeness sake (and since the Minetest documentation is a bit sparse) these are:

|Variable|Type|Description|
|--------|----|-----------|
|offset|float|The offset, to be added to the noise value. E.g. if set to 1.5 all noises will be 1.5 plus or minus the scale of the noise|
|scale|float|The amplitude of the noise. E.g. if set to 3.5 around an offset of 1.5 will result in values between -2.0 to 5.0|
|spread|vector3d|Size of the noise structures, i.e. the "frequency" of the noise. E.g. a larger spread will result in slower changes in terrain or 3D structures (less steep terrain, longer before an edge of a 3D structure is reached)|
|seed|integer|The base seed used to create per layer seeds. Each seed will result in completely different noise values e.g. terrain|
|octaves|integer|How many iterations of noise to apply. Higher values will run another noise on top of the previous one, adding more detail to the noise|
|persist|float|The persistence determines how strong the effect is of each octave, e.g. higher persistence will result in other octaves having more weight on the overall noise|
|lacunarity|float|The amount of detail to add or remove to each iteration (octave) of the noise, e.g. having a lacunarity value of more than 1.0 will result in finer grained detail for each layer|
|flags|string|The `eased`, `noeased` and `absvalue` flags that can be specified for the noise. `eased` smoothes the noise, `noeased` does not smooth it. `absvalue` takes the absolute value (so always positive) of the noise|

#### Example

    multi_map.register_global_2dmap(
        "height_map",
        {
            offset = 0,
            scale = 50,
            spread = {x=2048, y=2048, z=2048},
            seed = 6897925,
            octaves = 7,
            persist = 0.7,
            flags = "noeased",
        }
    )

Registers a global map called "height_map" with the specified noise parameters.

#### Notes
* See also https://dev.minetest.net/PerlinNoiseMap
* For an explanation of noise parameters, have a look at:
  * https://medium.com/@yvanscher/playing-with-perlin-noise-generating-realistic-archipelagos-b59f004d8401
  * http://flafla2.github.io/2014/08/09/perlinnoise.html
