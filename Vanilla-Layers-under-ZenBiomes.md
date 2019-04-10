Please read [[Biome Generation with ZenBiomes]] for information on how to use these objects.

The class `mods.zenbiomes.VanillaLayers` contains `Layer` representations of every biome generation layer that vanilla uses.

### `VanillaLayers.addIsland`

TODO: what does this layer do?

### `VanillaLayers.addMushroomIsland`

For every input pixel, this layer:
* checks the 4 neighboring pixels.
* if they are all ocean (id = 0):
  * has a 1 in 100 chance of changing the pixel in the middle to a Mushroom Island biome

In vanilla, this layer is applied very early on in the biome generation process. One pixel of mushroom island expands to fill the entire island.

### `VanillaLayers.addSnow`

This layer has a one-in-three chance of changing all non-0 (ocean) pixels to either 3-pixels or 4-pixels. `VanillaLayers.biome` treats these as a signal to add cold and icy biomes, respectively (TODO verify)

### `VanillaLayers.biome`

Colors in 1-, 2-, 3-, and 4-pixels with actual biomes. (Forge has patched this layer to also generate some modded biomes.)

TODO: more details.

### `VanillaLayers.biomeEdge`

Performs a few transformations to biomes that are next to different biomes:

* Extreme Hills turns into Extreme Hills Edge
* Mesa Plateau and Mesa Plateau F turns into Mesa
* Mega Taiga turns into Taiga
* Jungle turns into Jungle Edge
* A few other transformations (TODO)

TODO: more details.

### `VanillaLayers.deepOcean`

For every pixel in the input, if it and its four neighbors are all ocean, it get changed to Deep Ocean.

Applied early on.

### `VanillaLayers.temperatureEdge`

Part of the "Edge group" (all handled internally by the same GenLayer class).

For every 1-pixel in the input, if it's next to any 3- or 4-pixels, it gets changed to a 2-pixel.

### `VanillaLayers.heatIceEdge`

Part of the "Edge group" (all handled internally by the same GenLayer class).

For every 4-pixel in the input, if it's next to any 2- or 1-pixels, it gets changed to a 3-pixel.

### `VanillaLayers.specialEdge`

Part of the "Edge group" (all handled internally by the same GenLayer class).

Every non-0 pixel in the input has a 1/13 chance of... some crazy thing happening to it TODO figure out wtf is going on here?

### `VanillaLayers.fuzzyZoom`

Like `VanillaLayers.zoom`, but rougher!

### `VanillaLayers.hills(Layer parentRiver)`

This is not a layer - it's a function that returns a layer. (This is how I represent two-argument layers in ZenBiomes - a concept known as "currying".)

The layer that this function returns performs many transformations on biomes, usually of the "X -> X Hills" or "X -> X M" variety. The parentRiver layer (generated from riverInit, so it's a noise pattern) is used mainly as a source of entropy...? (TODO)

* A one in 29 chance of replacing the input pixel biome with its mutation. The 1 in 29 chance is determined from the random noise in `parentRiver`:
  * Plains to Sunflower Plains
  * Desert to Desert M
  * Extreme Hills to Extreme Hills M
  * Forest to Flower Forest
  * Taiga to Taiga M
  * Swampland to Swampland M
  * Ice Plains to Ice Plains Spikes
  * Jungle to Jungle M
  * Jungle Edge to JungleEdge M
  * Birch Forest to Birch Forest M
  * Birch Forest Hills to Birch Forest Hills M
  * Roofed Forest to Roofed Forest M
  * Cold Taiga to Cold Taiga M
  * Spruce Taiga to Mega Spruce Taiga
  * Redwood Taiga Hills to Redwood Taiga Hills M
  * Extreme Hills+ to Extreme Hills+ M
  * Savanna to Savanna M
  * Savanna Plateau to Savanna Plateau M
  * Mesa to Mesa (Bryce)
  * Mesa Plateau F to Mesa Plateau F M
  * Mesa Plateau to Mesa Plateau M
* If that did not happen, there's a two-in-three chance it will replace based on this table instead:
  * Desert to Desert Hills
  * Forest to Forest Hills
  * Birch Forest to Birch Forest Hills
  * Roofed Forest to Plains
  * Taiga to Taiga Hills
  * Redwood Taiga to Redwood Taiga Hills
  * Cold Taiga to Cold Taiga Hills
  * Plains to Forest Hills 1/3 of the time and Forest the other 2/3
  * Ice Plains to Ice Mountains
  * Jungle to Jungle Hills
  * Ocean to Deep Ocean
  * Extreme Hills to Extreme Hills+
  * Savanna to Savanna Plateau
  * Mesa Plateau and Mesa Plateau F with Mesa
  * 1/3 of the time, Deep Ocean to either Plains or Forest
* If this second table was used: 
  * There's a one-in-29 chance (?) of also applying the first table to that result, if there is a match
  * The biome will only actually be replaced if there are at least 3 matching biomes next to it!

Be aware that supplying this layer with biome IDs greater than 255 will spam the log. That's Mojang's fault, not mine.

### `VanillaLayers.hills.river(Layer parentRiver)`

Alias to the above.

### `VanillaLayers.island`

This layer does not have a parent, and thus ignores any parent layer you try to give it in ZenBiomes.

This is the initial biome generation layer. It does not take any input, and sets 90% of the output to 0-pixels and the other 10% to 1-pixels. Additionally it sets the pixel at 0, 0 to a 1-pixel.

### `VanillaLayers.addSunflowerPlains`

Has a 1 in 57 chance of changing a Plains pixel in the input to Sunflower Plains.

(MCP calls this `GenLayerRareBiome` but that name is very vague so I changed it.)

### `VanillaLayers.removeTooMuchOcean`

Breaks up large stretches of Ocean biome. For every pixel, if the four neighboring pixels are all Ocean, it flips a coin: tails, it replaces the pixel with Plains.

Since this layer is applied very early on, this single pixel placed will expand to a giant landmass.

### `VanillaLayers.river`

Places river biomes in some pattern.

TODO: analyze this, it seems to run some sort of edge-detection on `riverInit`.

### `VanillaLayers.riverInit`

All positive, non-zero values in the input are replaced with a random number between 1 and 300,000. Negative values are replaced with zero.

### `VanillaLayers.riverMix(Layer parentRiver)`

This is not a layer - it's a function that returns a layer. (This is how I represent two-argument layers in ZenBiomes - a concept known as "currying".)

The layer that this function returns mixes `parentRiver` layer into its input.

* If the input is an Ocean, Deep Ocean, or Mushroom Island Shore, it's left unchanged.
* If the river input has a River here, the river layer "cuts" through the main input.
  * Ice Plains biomes are replaced with Frozen Rivers.
  * Mushroom Island biomes are replaced with Mushroom Island Shore biomes.
  * Any other biomes are replaced with River biomes.

This is the final layer that vanilla applies.

### `VanillaLayers.riverMix.river(Layer parentRiver)`

Alias to the above.

### `VanillaLayers.shore`

Applies transformations to biomes next to oceans. TODO fill this out.

### `VanillaLayers.smooth`

Applies a smoothing filter to its input.

### `VanillaLayers.voronoiZoom`

Scales the input up exactly 4x, using an inscrutable algorithm.

### `VanillaLayers.zoom`

Scales the input up a little less than 2x, using a nice fractal algorithm.