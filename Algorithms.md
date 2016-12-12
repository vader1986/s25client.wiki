## General algorithm
1. Generate a fixed **number of points** along a regular grid according to the **map size**
2. Move each point into a random direction with fixed **velocity**
3. Iterate over each tile of the map
    1. Count the number of points within the **collection distance** according to the **collection strategy**
    2. Apply height values to the tile according to the **height table**
    3. Apply textures to the tile according to the **texture mapping**

### Parameters
* _map size_:
* _number of points_: 
* _velocity_:
* _collection distance_:
* _collection strategy_:
* _height table_:
* _texture mapping_:
