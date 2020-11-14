The *Building* category contains **7** modules, here they are.

## Bamboo Mat (`proton:bamboo_mat`)
Code for the module can be found [here](https://github.com/ProtonMC/Proton/blob/main/src/main/java/io/github/protonmc/proton/module/building/BambooMatModule.java).
Module by [@kara-b](https://github.com/kara-b).

This module adds a decorative Bamboo Mat block which can be placed directionally.

### Blocks
* Bamboo Mat (`proton:bamboo_mat`)
    * Directional

### Items
* Bamboo Mat (`proton:bamboo_mat`)
    * Made with 5 bamboo and 4 sticks

### Configuration
* `enabled`
    * Type: `boolean`
    * Description: Is the module enabled?
    * Default value: `true`

## Cobblestone Bricks (`proton:cobblestone_bricks`)
Code for the module can be found [here](https://github.com/ProtonMC/Proton/blob/main/src/main/java/io/github/protonmc/proton/module/building/CobblestoneBricksModule.java). Module by [@redcreeper14385](https://github.com/redcreeper14385).

This module adds decorative cobblestone and mossy cobblestone bricks. They also come in stair and slab form.

### Blocks
* Cobblestone Bricks (`proton:cobblestone_bricks`)
* Cobblestone Brick Stairs (`proton:cobblestone_bricks_stairs`)
    * Behaves like vanilla stairs
* Cobblestone Brick Slab (`proton:cobblestone_bricks_slab`)
    * Behaves like vanilla slabs
* Mossy Cobblestone Bricks (`proton:mossy_cobblestone_bricks`)
* Mossy Cobblestone Brick Stairs (`proton:mossy_cobblestone_bricks_stairs`)
    * Behaves like vanilla stairs
* Mossy Cobblestone Brick Slab (`proton:mossy_cobblestone_bricks_slab`)
    * Behaves like vanilla slabs


### Items
* Block Items for the above blocks

### Configuration
* `enabled`
    * Type: `boolean`
    * Description: Is the module enabled?
    * Default value: `true`

## Compressed Items (`proton:compressed_items`)
Code for the module can be found [here](https://github.com/ProtonMC/Proton/blob/main/src/main/java/io/github/protonmc/proton/module/building/CompressedItemsModule.java). Module by [@YTG1234](https://github.com/YTG1234).

This module adds a few compressed blocks mainly for storage, but some have abilities as well.

### Blocks
* Compressed Nether Star (`proton:compressed_nether_star`)
    * Immune to explosions
* Bluer Ice (`proton:bluer_ice`)
    * Configurable Slipperiness
* Bluest Ice (`proton:bluest_ice`)
    * Configurable Slipperiness
* Compressed Diamond Block (`proton:compressed_diamond_block`)

### Items
* Compressed Nether Star (`proton:compressed_nether_star`)
    * Crafted with 9 Nether Stars
* Bluer Ice (`proton:bluer_ice`)
    * Crafted with 9 Blue Ice items
* Bluest Ice (`proton:bluest_ice`)
    * Crafted with 9 Bluer Ice items.
* Compressed Diamond Block (`proton:compressed_diamond_block`)
    * Crafted with 9 diamond blocks.

### Configuration
* `enabled`
    * Type: `boolean`
    * Description: Is this module enabled?
    * Default value: `true`
* `bluerIceSlipperiness`
    * Type: `double`
    * Description: Determines the slipperiness value of the bluer ice block
    * Default value: `0.9998`
* `bluestIceSlipperiness`
    * Type: `double`
    * Description: Determines the slipperiness value of the bluest ice block
    * Default value: `1.1`
* `bluestIceLuminance`
    * Type: `int`
    * Description: Determines the luminance amount of the bluest ice block
    * Default value: `3`

## Magma Bricks (`proton:magma_bricks`)
Code for the module can be found [here](https://github.com/ProtonMC/Proton/blob/main/src/main/java/io/github/protonmc/proton/module/building/MagmaBrickModule.java). Module by [@TehcJS](https://github.com/TehcJS).

This module adds a magma bricks block with a stair, slab and wall variant.

### Blocks
* Magma Bricks (`proton:magma_bricks`)
* Magma Brick Stairs (`proton:magma_bricks_stairs`)
    * Behaves like vanilla stairs
* Magma Brick Slab (`proton:magma_bricks_slab`)
    * Behaves like vanilla slabs
* Magma Brick Wall (`proton:magma_bricks_wall`)
    * Behaves like vanilla walls

### Items
* Block Items for the above blocks

### Configuration
* `enabled`
    * Type: `boolean`
    * Description: Is this module enabled?
    * Default value: `true`

## Stained Planks
Code for the module can be found [here](https://github.com/ProtonMC/Proton/blob/main/src/main/java/io/github/protonmc/proton/module/building/StainedPlanksModule.java). Module by [@redcreeper14385](https://github.com/redcreeper14385).

This module adds, well, stained planks! (Also slabs and stairs)

### Blocks
* White Stained Planks (`proton:white_stained_planks`)
* Orange Stained Planks (`proton:orange_stained_planks`)
* Magenta Stained Planks (`proton:magenta_stained_planks`)
* Light Blue Stained Planks (`proton:light_blue_stained_planks`)
* Yellow Stained Planks (`proton:yellow_stained_planks`)
* Lime Stained Planks (`proton:lime_stained_planks`)
* Pink Stained Planks (`proton:pink_stained_planks`)
* Gray Stained Planks (`proton:gray_stained_planks`)
* Light Gray Stained Planks (`proton:light_gray_stained_planks`)
* Cyan Stained Planks (`proton:cyan_stained_planks`)
* Purple Stained Planks (`proton:purple_stained_planks`)
* Blue Stained Planks (`proton:blue_stained_planks`)
* Brown Stained Planks (`proton:brown_stained_planks`)
* Green Stained Planks (`proton:green_stained_planks`)
* Red Stained Planks (`proton:red_stained_planks`)
* Black Stained Planks (`proton:black_stained_planks`)

*did you seriously think I'm going to write all the slabs and stairs as well?*

### Items
* Block Items for the above Blocks

**Recipes are what you'd expect from slabs and stairs**.

### Configuration
* `enabled`
    * Type: `boolean`
    * Description: Is this module enabled?
    * Default value: `true`

## Thatch
Code for the module can be found [here](https://github.com/ProtonMC/Proton/blob/main/src/main/java/io/github/protonmc/proton/module/building/ThatchModule.java). Module by [@kara-b](https://github.com/kara-b).

This module adds a Thatch block that reduces your fall damage.

### Blocks
* Thatch (`proton:thatch`)
    * Is flammable
    * Reduces your fall damage by a configurable amount
    * Is compostable
* Thatch Slab (`proton:thatch_slab`)
* Thatch Stairs (`proton:thatch_stairs`)

### Items
* Block Items for slab and stairs
    * Crafted as you'd expect
* Thatch (`proton:thatch`)
    * Crafted using 4 wheat, reversible

### Configuration
* `enabled`
    * Type: `boolean`
    * Description: Is this module enabled?
    * Default value: `true`
* `fallDamageMultiplier`
    * Type: `double`
    * Description: The amount the fall damage is multiplied by when landing on the thatch block
    * Default value: `0.5`

## Turf
Code for the module can be found [here](https://github.com/ProtonMC/Proton/blob/main/src/main/java/io/github/protonmc/proton/module/building/TurfModule.java). Module by [@kara-b](https://github.com/kara-b).

This module adds a Turf block.

### Blocks
* Turf (`proton:turf`)
    * Has the grass texture on all sides
    * Picks up the grass color from the biome
* Turf Slab (`proton:turf_slab`)
    * Behaves like the Turf block
* Turf Stairs
    * Behaves like the turf block

### Items
* Block Items for slab and stairs
* Turf (`proton:turf`)
    * Crafted using 4 grass blocks

### Configuration
* `enabled`
    * Type: `boolean`
    * Description: Is this module enabled?
    * Default value: `true`
