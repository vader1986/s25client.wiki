## General algorithm
1. Generate a fixed **number of points** along a regular grid according to the **map size**
2. Iterate over each point
    1. Move point with fixed **velocity** into a direction defined by the **movement strategy**
    2. Check the **boundary condition** for the point and move the point outside of the boundary area
3. Iterate over each tile of the map
    1. Count the number of points within the **collection distance** according to the **count strategy**
    2. Apply height values to the tile according to the **height function**
    3. Apply textures to the tile according to the **texture mapping**

### Parameters
* _map size_: width and height of the map in tiles. Both must be of the power of 2.
* _number of points_: the number of points distributed all over the map.
* _velocity_: velocity of the points into the random direction (range: 0-1). Velocity of 1.0 means that each point is shifted by the distance of the upper left corner of the map to the bottom right corner.
* _movement strategy_: may define a particular strategy for defining the direction for the point movement. E.g. a point might want to move towards the map center with higher likelihood or a point prefers to move towards point clouds.
* _boundary condition_: minimum distance of each point to the edge of the map (range: 0-1). Distance of 1.0 means that each point is shifted by the distance of the upper left corner of the map to the bottom right corner.
* _count strategy_: strategy applied to count points around a position
* _collection distance_: distance to the tile to consider a point for counting (range: 0-1). Distance of 1.0 means that each point is shifted by the distance of the upper left corner of the map to the bottom right corner.
* _height function_: a function which describes how to map the point-count for each tile to a height value.
* _texture mapping_: definition of the textures according to height values

## Landscape placement
After the execution of the general algorithm there are only height values and textures applied to the s2 map. There are still some missing entities such as the players' headquarters, trees, stones and other resources as well as additional landscape features. Within this chapter I try to discuss physical and non-physical approaches to improve the visual appearance of the map.