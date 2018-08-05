Trying to visualize the noise mixing of world corners in order to fix it:

    |-----|-----|-----|-----|
    | 11  | 11  | 11  | 11  |
    |     |     |     |     |
    |-----|-----|-----|-----|
    | 11/ | 11/ | 11  | 11  |
    | 9   | 9   |     |     |
    |-----|-----|-----|-----|
    | 9   | 9   | ?   | 10/ |
    |     |     |     | 11  |
    |-----|-----|-----|-----|
    | 9   | 9   | 10/ | 10  |
    |     |     | 9   |     |
    |-----|-----|-----|-----|

At mapchunk "?" the 3 noises of 9, 10 and 11 must be mixed ... Maybe there still is a way around it ... But with 3 noises, the algorithm probably is: Mix 10 and 9 on X axis, then take that resulting 11/9 noise and mix it with 11 on the Y axis.

Special case for the 11/9 mapchunks: Normally this would be a mirroring area, but for the corner, noise mixing must take place instead and one of the noises must continue to be mirrored at the very edge.

As an alternative, the following could also be done and the "S" areas can be filled with (inaccessible) skyrock:

    |-----|-----|-----|-----|
    | S   | S   | S   | 11  |
    |     |     |     |     |
    |-----|-----|-----|-----|
    | S   | S   | S   | 11  |
    |     |     |     |     |
    |-----|-----|-----|-----|
    | S   | S   | S   | 10/ |
    |     |     |     | 11  |
    |-----|-----|-----|-----|
    | 9   | 9   | 10/ | 10  |
    |     |     | 9   |     |
    |-----|-----|-----|-----|

Maybe make this configurable in order for a modder to fix OOM errors, if they occur.