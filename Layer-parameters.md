- ### biomes
Список биомов слоя. 
  - Type: _[Biome](https://github.com/neki-dev/gen-biome/wiki/Biome-parameters)[]_

- ### parameters
Параметры генерации.
  - Type: _object_
    - __frequencyChange__ - Частота смены биомов.
      - Type: _number_
      - Default: _10_
      - Min: _1_
      - Max: _100_

    - __sizeDifference__ - Разница размера биомов.
      - Type: _number_
      - Default: _1.1_
      - Min: _0.1_
      - Max: _5.0_

    - __bordersPuriry__ - Чистота краев биомов.
      - Type: _number_
      - Default: _10_
      - Min: _4_
      - Max: _20_