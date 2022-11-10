## Phaser example

```js
import GenBiome from 'gen-biome';

// ...
create() {
    // Generate map
    const map = new GenBiome({ 
        width: 600, 
        height: 400, 
        layers: MAP_BIOM_LAYERS 
    });
    map.generate();
    const matrix = map.getMatrix();

    // Create tilemap
    const map = this.make.tilemap({
      data: matrix.map((y) => y.map((x) => x.tileIndex)),
      tileWidth: 16,
      tileHeight: 16,
    });

    // Add textures
    const tileset = map.addTilesetImage('tilesetmap');
    map.createLayer(0, tileset);

    // Add collisions
    map.setCollision([BiomeKey.MOUNT]);
}
```

```js
const MAP_BIOM_LAYERS: BiomeLayer[] = [
  { // LANDSCOPE
    parameters: {
      frequencyChange: 10,
      sizeDifference: 2.3,
      bordersPuriry: 10,
    },
    biomes: [{
      data: { tileIndex: BiomeKey.WATER },
      breakpoint: [0.0, 0.2],
    }, {
      data: { tileIndex: BiomeKey.SAND },
      breakpoint: [0.2, 0.3],
    }, {
      data: { tileIndex: BiomeKey.GROUND },
      breakpoint: [0.3],
    }],
  },
  { // MOUNT
    parameters: {
      frequencyChange: 10,
      sizeDifference: 1.3,
      bordersPuriry: 20,
    },
    biomes: [{
      data: { tileIndex: BiomeKey.MOUNT },
      breakpoint: [0.3],
    }],
  },
];
```