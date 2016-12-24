## Folder structure
_s25client/src/algorithm_:
* contains general spatial data structures (int/double point classes)
* utility classes for point generation and manipulation

_s25client/src/mapGenerator_:
* classes related to map generation

## Classes, structs and enums
* Brush, BrushParams, BrushSize
    - The _Brush_ class is a utility which applies a certain function to a specific area on the map
    - _BrushSize_ defines different size of areas which can be painted by a _Brush_
    - The _BrushParams_ are passed to the brush function which is applied when painting a vertex of the map
* Map
    - The _Map_ is the data structure to store map related information in
    - The _Map::CreateArchive_ method can be used for serialization of the map data
* MapGenerator
    - is a wrapper to easily create a new random map by defining generation settings (MapSettings), map style and an output file
    - is choosing and calling the implementation of the random map generator for a specific map style
* MapSettings
    - are specific, map-style independent settings taken into account for random map generation
    - such as number of players, width, height, etc.

