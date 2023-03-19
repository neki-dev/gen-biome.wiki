Biome contains generation parameters and data that will be placed in map matrix.

.

- ### __breakpoint__
Minimum and maximum biome height limit. 

Maximum height is equal to value of layer parameter `sizeDifference` (default: 1.1)
  - Type: _object_
    - __min__ - Lower biome height.
      - Type: _number_
      - Default: _undefined_
    - __max__ - Upper biome height.
      - Type: _number_
      - Default: _undefined_

.

- ### __data__
Biome custom data. 

They can be accessed using functions `getAt` or `getMatrix`
  - Type: _object_