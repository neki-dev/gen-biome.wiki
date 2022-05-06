## Map create
```js
const gb = new GenBiome(parameters: MapParameters)
```
- Args
  - parameters: [MapParameters](https://github.com/neki-dev/gen-biome/wiki/Map-parameters)

### Add layer to map
```js
gb.addLayer(layer: BiomeLayer)
```
- Args
  - layer: [BiomeLayer](https://github.com/neki-dev/gen-biome/wiki/Layer-parameters)

## Generation
```js
gb.generate()
```
```js
gb.refreshSeed()
```

## Using

**Получить исходную матрицу карты.**
```js
gb.data
```

**Получить матрицу карты со значениями tileIndex.**
```js
gb.getTilesMatrix(): number[][]
```
- Returns: _number[][]_

**Получить матрицу коллизий карты.**
```js
gb.getCollideMatrix(): (1 | 0)[][]
```
- Returns: _(1 | 0)[][]_

**Получить данные биома в определенной позиции карты.**
```js
gb.pickBiomeAt(x: number, y: number): Biome | null
```
- Returns: _[Biome](https://github.com/neki-dev/gen-biome/wiki/Biome-parameters)_

**Получение данных всех биомов карты.**
```js
gb.getBiomes(): Biome[]
```
- Returns: _[Biome](https://github.com/neki-dev/gen-biome/wiki/Biome-parameters)[]_