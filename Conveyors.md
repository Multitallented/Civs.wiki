## Conveyors
Conveyors are minecart tracks built between regions, which allow the transportation of items from a producing region to a consumer one. They are useful, for instance, to automatically transport Cobblestone from Quarries to Stone Works.

### Setup
These are the steps to build a conveyor:

1. Place a **sloped** Powered Rail somewhere inside the producing region. Make sure it is activated.
2. Build a track from the rail at step 1 to the consumer region. A minecart will travel using this track, so place powered rails accordingly to keep its speed.
3. Place a Minecart with Chest inside the producing region's chest.

If the setup was sucessful, a minecart will start transporting items between the regions.

There's a [video](https://www.youtube.com/watch?v=oIbgkKdl7tU) showing these steps in-game.

### Limitations
Conveyors cannot move items to from the same producer to multiple regions. For that, build a conveyor from the producing region to a Warehouse.

### List of Conveyor-enabled Regions
Name | Item
---|---
Bakery | Bread
Flint Works | Flint
Gold Infuser | Golden Carrot
Iron Works | Iron Pickaxe
Lava Works | Lava Bucket
Mill | Bread
Stone Works | Stone Pickaxe
Chicken Coop | Feather
Rabbit Hutch | Rabbit
Ranch | Beef
Apple Orchard | Apple
Carrot Farm | Carrot
Cocoa Farm | Cocoa Beans
Ender Pearl Farm | Ender Pearl
Fishing Hut | Salmon
Melon Farm | Melon Slice
Potato Farm | Potato
Pumpkin Farm | Pumpkin
Sugar Cane Farm | Sugar Cane
Wheat Farm | Wheat
Acacia Lumberyard | Acacia Log
Birch Lumberyard | Birch Log
Dark Oak Lumberyard | Dark Oak Log
Jungle Lumberyard | Jungle Log
Oak Lumberyard | Oak Log
Spruce Lumberyard | Spruce Log
Coal Mine | Coal
Diamond Mine | Diamond
Gold Mine | Gold Ingot
Gunpowder Mine | Gunpowder
Iron Mine | Iron Ingot
Lapis Mine | Lapis Lazuli
Obsidian Mine | Obsidian
Red Sand Pit | Red Sand
Sand Pit | Sand

## Custom Regions
### Conveyor Region Effect
For a region to transport items using a conveyor, they must have the `conveyor:block_name` effect set in its configuration. For example, to export Stone Pickaxes from a region, use:
```yaml
effects:
- conveyor:STONE_PICKAXE
```
You only need to specify items a region will **export**, not import.
