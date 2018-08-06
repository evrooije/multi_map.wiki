#### Syntax

    multi_map.register_linked_layer(source_layer, edge, target_layer,
                                    [link_back])

#### Parameters
|Parameter|Type|Description|
|---------|----|-----------|
|source_layer|integer|The layer from which to make the connection|
|edge|multi_map.world_edge (integer)|The edge on which to connect the source layer to the target|
|target_layer|integer|The layer to connect to|
|link_back|boolean|Optional, whether the target layer should be linked back to the source layer on the opposite edge. If nil, then the default is true|

#### Description
Links one layer to another, or if both source and target are the same it links one edge of the layer to the other edge of that same layer. Linking layers means that:

* The noise of one layer is mixed with the noise of the other layer near the world edge, resulting in a smooth transition of terrain, cave, etc. noises from one layer to another
* Even closer to the world edge, the noise of the other layer takes over. This is called mirroring
* When the player moves towards the edge, the player is teleported to the other layer

The `link_back` parameter ensures that a source layer linked to a target is also linked the other way around. E.g. if layer 1 is linked with layer 2 on the positive X edge, layer 2 is automatically linked back to layer 1 on the negative X edge. Passing false effectively means that if you move towards the edge and are teleported to the other layer, you cannot return by moving back. If `link_back` is not specified (nil), the default behavior is to link back as that is the most common use of layer linking. A value of false could be used in e.g. a level progression scenario where a player needs to progress but cannot move back.

Since mirroring has already taken place on these edges, the noise on the negative X and negative Z edges is unaffected. Ergo, noise mixing and mirroring only takes place on the two positive edges. This means that if you link layer 1 with layer 2 on the positive X edge, noise mixing and mirroring takes place in layer 1 only at that edge. If you link layer 1 with layer 2 on the negative X edge, noise mixing and mirroring takes place in layer 2 on the positive X edge! There is absolutely no need to spend memory and computational resources to mix/ mirror on all edges. Once mirroring has taken place, the other layer has taken over. In the other layer on the opposite side, nothing needs to be done, to avoid wasting sparse resources.

In the other layer on the opposite side (or, just the opposite side in case a layer is linked to itself), the mapchunk at the very edge is "skipped" meaning that no terrain is generated. Instead, skyrock is generated. This is to ensure that there are no water spills or accidental movement of the player into this area resulting in a fall to death. Keep this in mind, especially when not linking back layers (preventing movement back), as you will notice that you cannot reach the very edge of the world. This skipping is just a mechanism to align the noise with the mirrored noise on the other side and to avoid duplicate noise mixing being necessary.

If two different layers are linked, you can effectively move up or down a layer by passing the teleportation point. If you link a layer to itself, you basically wrap around to the other edge of the same layer when crossing the teleportation point.

#### Example

    multi_map.register_linked_layer(19, multi_map.world_edge.POSITIVE_X,
                                    20, true)

Links layer 19 with 20 on layer 19's positive X edge, and link back (20 to 19) on the negative X edge of layer 20.

#### Notes
* You can use the constants in [[multi_map.world_edge]] to easily specify the edge parameter in the call to this function.
* Keep in mind that during noise mixing, two arrays are mixed together. This could result in a spike in memory use so keep a close eye on that
* Make sure that the global [[multi_map.wrap_layers]] is set to true for noise mixing and mirroring to actually take place