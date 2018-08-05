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

At mapchunk "?" the 3 noises of 9, 10 and 11 must be mixed ...? Maybe there still is a way around it ... Special case for 11/9: Normally this would be a mirroring area, but for the corner, noise mixing must take place instead.
