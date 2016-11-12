## Island maps
1. create 16x16 areas
2. half-random player placement in a circle around the map
3. foreach 16x16 area
    1. if not player position & not randomly chosen as uninhabited island (shouldn’t be next to player area)
        1. continue with next area
    2. create small elevation around the center (the further away it goes, the more likely to stop the elevation, but not directly around the coastal
    3. (very) small, additional random hills around the entire area
    4. custom, larger hill close to the player (later-on used as mountain)
    5. player standard resources around the center of the area (trees, stone, mountain-resources)
4. foreach tile on the map
    1. choose texture type according to elevation
