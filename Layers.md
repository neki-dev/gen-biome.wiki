Layering is used for more detailed generation settings.

.

- ### biomes
List of layer biomes. 
  - Type: _[Biome](https://github.com/neki-dev/gen-biome/wiki/Biomes)[]_

.

- ### parameters
Generation parameters.
  - Type: _object_
    - __frequencyChange__ - Biome change frequency.
      - Type: _?number_
      - Default: _10_
      - Min: _1_
      - Max: _100_

    - __sizeDifference__ - Biome size difference.
      - Type: _?number_
      - Default: _1.1_
      - Min: _0.1_
      - Max: _5.0_

    - __bordersPurity__ - Biome edge cleanliness.
      - Type: _?number_
      - Default: _10_
      - Min: _4_
      - Max: _20_