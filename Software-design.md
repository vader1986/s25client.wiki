All (new) classes are placed under:
- s25client/src/mapGenerator

Most important are:
* Generator
    - abstract class which defines a general method for map generation
    - provides a couple of useful functions for resource-placement which may be used in sub-classes
    - each sub-class implements a different style of random maps (RandomMapType enumeration)
* MapGenerator
    - is a wrapper to easily create a new random map by defining generation settings (MapSettings), map style (RandomMapType) and an output file
    - is choosing and calling the implementation of Generator-class for a specific map style (RandomMapType)
* MapSettings
    - are specific, map-style independent settings taken into account for random map generation
    - such as number of players, width, height, etc.


