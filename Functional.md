# Map instance

**Create map instance.**
```js
const gb = new GenBiome(parameters: MapParameters)
```
- Args
  - parameters: _[MapParameters](https://github.com/neki-dev/gen-biome/wiki/Map-parameters)_

# Layers

**Add layer on map.**
```js
gb.addLayer(layer: BiomeLayer)
```
- Args
  - layer: _[BiomeLayer](https://github.com/neki-dev/gen-biome/wiki/Layers)_

**Remove all layers from map.**
```js
gb.clearLayers()
```

# Seed

**Generate a new unique seed.**
```js
GenBiome.generateRandomSeed()
```
- Returns: _number[]_

**Set custom map seed.**
```js
gb.setSeed(seed: number[])
```
- Args
  - seed: _number[]_

**Get current map seed.**
```js
gb.getSeed()
```
- Returns: _number[]_


# Generation

**Generate map data.**
```js
gb.generate()
```

# Usage

**Get map size.**
```js
gb.width
```
- Type: _number_
```js
gb.height
```
- Type: _number_

**Get map data as matrix.**
```js
gb.getMatrix()
```
- Returns: _object[][]_

**Get map data at position of matrix.**
```js
gb.getAt(x: number, y: number)
```
- Args
  - x: _number_ - Position X
  - y: _number_ - Position Y
- Returns: _object_

**Replace map data at position of matrix.**
```js
gb.setAt(x: number, y: number, data: object)
```
- Args
  - x: _number_ - Position X
  - y: _number_ - Position Y
  - data: _object_ - New map data
