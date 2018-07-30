#### Description
This setting controls the mapchunk where to start generating layers, sort of a Y starting point in mapchunks. It should be used in conjunction with [[multi_map.number_of_layers]] and [[multi_map.layer_height_chunks]] to configure the overall layout of the layers on the Y axis.

#### Example

    multi_map.number_of_layers = 10
    multi_map.layers_start_chunk = 20
    multi_map.layer_height_chunks = 40

Sets the total number of layers on the Y axis to 10, starting 20 mapchunks ( = 1600 nodex) above minimum Y. Each layer is 40 map chunks high ( = 3200 nodes).

#### Notes
* The Y starting point of the layers must be set during the mod initialization phase and before any mapgen on_generate calls are made
* The number of layers times the layer height plus the Y position where to start generating layers may not exceed 61840