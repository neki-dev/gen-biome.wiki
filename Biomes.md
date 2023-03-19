Biome contains generation parameters and data that will be placed in map matrix.

.

- ### __breakpoint__
Lower and upper biome boundaries. 

Maximum of upper boundary is equal to value of layer parameter `sizeDifference` (default: 1.1)
  - Type: _object?_
    - __min__ - Lower biome boundary.
      - Type: _number?_
      - Default: _0_
    - __max__ - Upper biome boundary.
      - Type: _number?_

.

- ### __data__
Biome custom data. 

Data can be accessed using functions `getAt` or `getMatrix`
  - Type: _object_