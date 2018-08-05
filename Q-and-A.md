#### What inspired you to create this mod?
* I wanted to create a new subgame that would use layers to mimic a larger world area
* I wanted to be able to support different types of world in this game as well
* I love duane's underworlds mod!! A beautiful example of effective use of the Y space: https://github.com/duane-r/underworlds and https://forum.minetest.net/viewtopic.php?t=16529
* I love paramat's floatlands!! https://forum.minetest.net/viewtopic.php?f=9&t=9175 and of course part of the mgv7 mapgen
* These discussions have been around for a while: https://forum.minetest.net/viewtopic.php?f=3&t=17773&hilit=floatlands#p274519, https://forum.minetest.net/viewtopic.php?f=5&t=9183, https://forum.minetest.net/viewtopic.php?f=11&t=10753
#### What's wrong with the current world size?
Nothing, if that suits your need then by all means stick to that! However there are some that would like to see a bigger world and some that would like to more effectively use the space on the Y axis. This mod is for those that do aiming to support that goal.

#### Why use this instead of existing underworld/ overworld mods and mapgens?
There are some wonderful mods out there, absolutely! It's just too bad multi_map did not exist yet. For various reasons:
* If you have various mods, they may all be using their own noises which can lead to bad performance and OOM errors in LuaJIT
* In addition, for some it is easy to just move them around and place them higher or lower by changing one or two variables, for some this is however less trivial, and for some this might completely break the mod and require lots of digging through and changing code that is not always easy to understand
* There is no standardized way of doing this, so people that want to have two or more overworld/ underworld mods will need to make changes to the code to avoid clashes on Y levels or having to optimize noises to avoid OOM errors, etc.
* Adding a world layer on the positive Y axis will inevitably lead to lighting errors due to there only being one water_level. This is especially apparent when there are large cave systems. E.g. if I wanted to use some of the positive Y space for duane's underworlds mod, I'd be in a lot of trouble due to the daylight being applied
* You cannot properly reuse the game's mapgen mechanic as that works completely differently, only supports one water level requiring you to roll your own, having to carve out the layer of rock to create your new layer, etc.

In short, different systems, different mechanics, all kinds of limitations, no flexibility. If you want to create 100 stacked worlds using what currently is available, I wish you luck. With multi_map, this is possible **with just 3 lines of code**! But again, it depends on your use case. If you want a couple of underworlds, duane's underworlds is a very good and wonderful fit. If you want to go beyond this, then it's worth considering multi_map.

#### The map generator plugins are crap a.k.a. why are there no biomes?
This is under development. At the time of writing there are just 3 map generators that work. For demo purposes there is a port of paramat's levels mapgen and a singlenode layer generator. The singlenode "simple" generator was created mainly to test the mod, but you might find other uses (e.g. in a creative world). The testauri mapgen is one being developed for a subgame of mine. I will look into either extending levels or porting more mapgens to multi_map. This way, hopefully, this mod can create a more of the shelf experience for those that want to have the layers for single player games.

#### When I use 2D noises, will they not get created for each layer and cause memory issues?
There is a mechanism that allows you to register noises with multi_map globally. So instead of registering them in your own mod, you can register them with multi_map and multi_map will make sure that a different seed is used for each layer. 3D noises can obviously be used for all layers (as long as you keep using the absolute minp.y and maxp.y, and not the offset ones!) as they produce different noises for the different Y levels anyways.

2D noises are a bit more complicated as one does not want to keep a reference to the noise and map especially for a large amount of layers. Therefore during 2D noise registration we create a mapgen param table with pseudo randomized seeds for each layer and based on a set of initial values. During the `on_generated` step the actual perlin noise is retrieved using the params for that layer and stored in the map (contrary to best performance practices).

#### Wait ... What? You get the noise and the map on each on_generated callback? But does this not cause performance issues??
Look at it this way: Keeping all these noises and maps in memory is not an option, so we have to recreate them during the `on_generated` call. Yes it most likely slows down the mapgen, of course, but probably not by all that much. What you get in return is support for many layers each having a different terrain. It actually provides this in the most efficient way possible. Also, if you add more layers it will not get any slower, and it will not consume any more memory than having one layer!

In addirion, when we retrieve the 2D noise for a certain layer L, we actually cache it. Now if the next map chunk that is being generated is on the same layer L, we just fetch the last used noise from the cache. If we switch to another layer, we get the noise with the params for that particular layer. Therefore, if someone is traveling in the world within the same layer, there is a good chance that the cache is hit and we do not have to deal with the recreation of the noise.

Unfortunately this cannot be done for the noise maps as they are dependent on the xz position which is different for each chunk. They are however still cached for the duration of the `on_generated` call and available to each and every generator in case you have multiple "chained" map generators doing work on a single layer.

E.g. suppose you have two generators A and B for layer L. Generator A retrieves the height map H to create the terrain. This map is now cached for the remainder of the `on_generated`. The next step in the chain is generator B which decorates the terrain with plants and trees. It could use the same height map H to determine the Y position for these plants and trees, and when it does it will get the cached version.

All in all, it is a bit slower but it tries to do it as efficiently as possible, both performance wise and memory wise.

TBC