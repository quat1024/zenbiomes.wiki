ZenBiomes allows you to have complete control over the appearance of the biome placement map in Minecraft. The biome placement map is a two-dimensional field that spans the entire diameter of the Minecraft overworld. It's used both to determine what biome a particular column will be in the world, and by the world generator to figure out how to fill in the world with blocks.

By controlling the biome placement map, you can control what biomes appear where in the world. This has surprisingly powerful results on the game: you can generate an island in the middle of an ocean, for example, by just putting a dot of not-ocean in the middle of an ocean.

It's important to understand how biome placement works in vanilla, so you can improve upon it in your own ways.

# Layers

The biome placement map in vanilla is generated using a big pile of `GenLayer` functions. `GenLayer`s are a bit like filters in any sort of image-editing program: they take in a region of biomes as input, perform some processing on it, and output the result.

Vanilla has 21 unique `GenLayer`s it uses for biome generation, but since they are reusable, vanilla biomes are actually generated with a 43-tall stack of layers (45 for Large Biomes worlds). In this way, the complicated shape of the biome generation map can be composed out of smaller, simpler, and reusable components.

`GenLayer`s are infamously a sort of abstract and nebulous concept, so let's quickly go over a few examples.

## `GenLayerSmooth`

(add a picture of genlayersmooth)

This layer is a bit like a "blur" filter - it sands off sharp corners and removes rough edges from the biome map, producing a cleaner look. It's one of the final functions that's applied.

## `GenLayerShore`

(add a picture of genlayershore)

This layer performs a few replacements on biomes, dependending on what other biomes are nearby:

* Mushroom Island biomes next to oceans turn into Mushroom Island Shore biomes;
* Jungle biomes turn into Beach biomes when next to ocean, and Jungle Edge when next to certain other biomes;
* Extreme Hills biomes next to oceans turn into Stone Beach biomes;
* Most other biomes next to oceans turn into Beach biomes.

This transformation is responsible for a lot of the biome variety in Minecraft.

## `GenLayerZoom`

(add a picture of a few copies of genlayerzoom)

This layer is quite interesting - it takes in a biome region, and outputs a *scaled-up version* of it. The scaling algorithm used scales things up to about twice as large as they were, but it's very wobbly, fractally, and random. This layer is responsible for much of the overall shape and character of landmasses and biomes in Minecraft.

There's also a `GenLayerFuzzyZoom` variant which is even *more* rough, and a `GenLayerVoronoiZoom` which uses a different algorithm to scale the biome map up 4x in one go.

Vanilla tends to apply this layer multiple times in a row to achieve the desired effect and scale. The amount of times this layer is applied is the difference between normal worlds and Large Biomes worlds - 4 normally, 6 in Large Biomes.

## `GenLayerBiome`

(add a picture of genlayerbiome)

This is where a lot of the magic happens relating to large-scale biome placement. Many `GenLayer`s that happen before this one in vanilla generation use "plains biome" as a template that means "some land is here, but I don't know what type yet"; `GenLayerBiome` is reponsible for coloring in all these leftover plains biomes.

It's also responsible for temperature variations: to the best of its ability, it places hot biomes next to other hot biomes and cold biomes next to other cold biomes.

You'll notice that the biome map after this layer runs looks like a complete mess. `GenLayerBiome` only places a single pixel of each biome on the map. These are then blown up to more reasonable sizes using a big stack of `GenLayerZoom`s; these are also what give the biomes more definition and shape. `GenLayerBiome` doesn't deal at all with overall biome shape. (This is a good example of how multiple layers are used to achieve a more complicated effect than any single one of the layers is responsible for.)

Through some Forge patchery, this layer is also where modded biomes begin appearing on the map.

## `GenLayerIsland`

(add a picture of genlayerisland)

This is the only vanilla layer that doesn't have a parent - all other layers have `GenLayerIsland` as a parent (or grandparent, or great-grandparent, or...)

It has a 10% chance of coloring in a spot with a plains biome, and colors everything else with ocean. It also colors the pixel at 0, 0 with a plains biome, to ensure there's some land next to spawn. (Later, `GenLayerBiome` will likely overwrite the plains biome with a different biome, but the overall shape of the landmass will stay roughly the same.)

Since there are so many zoom layers placed ahead of this one, even just one pixel on this scale represents an entire landmass in the final product. (TODO find out how much that is lol)

## `GenLayerRiverMix`

(add a picture of genlayerrivermix)

This layer takes *two* parents: a biome segment, and a river segment (generated separately). `RiverMix` overlays the river map onto the main biome map, ignoring oceans, and overlaying a Frozen River instead in cold biomes.

## But wait there's more

Vanilla has many more `GenLayer`s than just these: check the rest of the documentation for more examples.

# Fine Print

Some other important miscellaneous facts about layers that might prove useful.

## Layer Seeding

Layers have a *seed* value, used to determine the exact shape of the randomness in that layer. Since layers are sampled at potentially lots of different sizes and scales, it's important that the random number generator always returns the same sequence for a given X and Z position. The random seed of a layer is independent from all the other layers, so a layer can be inserted in the middle and other layers won't change (e.g. this is how 1.13 introduced the Bamboo Forest biome without moving any other biomes around). (Note that when using ZenBiomes, this isn't the case if you let me automatically assign the seed.)

## Low and High Detail Maps

Minecraft actually uses two biome maps. One pixel in the high detail map represents one column of blocks in the world, and one pixel in the low detail map represents a 4x4 region of pixels in the high detail map. In other words, the low-detail map is four times smaller than the high-detail map; pixel (800, 200) in the HD map is probably the same as pixel (200, 50) in the LD map.

Minecraft uses the two at different times in world generation internals, but it always assumes there is that relation between their dimensions. If the relation does not hold, **very strange and unexpected artifacts will start to appear in world generation,** such as biomes generating a huge amount of the "wrong" land type:

(add that picture)

## Persistence

Much like how a chunk full of blocks isn't regenerated when you leave and come back, the biome map is only generated once for a particular chunk and is saved into the world file. Unfortunately this means you will have to generate a new world to see any changes you make to the biome map. (But it's also the reason modded devices and machines can change biomes, too.)