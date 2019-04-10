## Prerequisites

You should read the [[Biome Generation in Vanilla]] page first to get an understanding of how biomes generate. You should also be a little familiar with how events work in CraftTweaker.

## Motivation

Vanilla-style `GenLayer`s are very clunky to use. To make layers more expressive and (hopefully!) easier to use, I lean into the function-composition aspect of them, and provide an abstraction over them in ZenBiomes, called `Layer`. `Layer`s are more easily composable and chainable than vanilla layers, can be configured, and need less "boilerplate" to use effectively.

# Getting Started

Your basic script skeleton.

    import mods.zenbiomes.ZenBiomes;          //the main zenbiomes class
    import mods.zenbiomes.InitBiomeGensEvent; //the event fired whenever biomes can be changed
    import mods.zenbiomes.Layers;             //functions for working with layers
    import mods.zenbiomes.VanillaLayers;      //wrappers for all vanilla layers

    ZenBiomes.add(function(event as InitBiomeGensEvent) {
      //will get called whenever it's time to set up biomes
    });

What can `InitBiomeGensEvent` do?

    ZenBiomes.add(function(event as InitBiomeGensEvent) {
      var seed = event.seed; //the world's seed.
      var type = event.worldType; //the name of the world's type e.g. "default", "flat", "amplified"
      //hopefully more getters coming soon, these are hard to add though due to tech limitations

      var ld = event.lowDetail; //the low-detail biome map
      var hd = event.highDetail; //the high-detail biome map

      event.lowDetail = some layer... //overwrite the low-detail biome map
      event.highDetail = some layer... //overwrite the high-detail biome map

      event.chainLowDetail( some layer... ); //compose a layer or group of layers onto the end of the low-detail biome map
      event.chainHighDetail( some layer... ); //compose a layer or group of layers onto the end of the high-detail biome map
      event.chain( some layer... ); //compose a layer or group of layers onto the end of *both* biome maps
    });

Most of these functions have to do with Layers. See these pages for more information about the layers you have available in ZenBiomes and how to obtain them:

* To
* add
* kthx

You can call the following functions on layers:

### `myLayer.seed(long seed)`

Sets the random seed of this layer. If you do not set the random seed of a layer, it's derived from the random seed of its child layer plus one.

**It's probably a good idea to manually seed layers, especially those early on in the world generation process, since they have a large effect on biome placement and shape.** Seeding a layer is optional, but if you reopen a world where important biome layers have a different seed than they used to, you might get chunk-walling artifacts (similar to changing a world's random seed partway through playing).

### `myLayer.then(Layer... otherLayers)`

Returns a new layer, whose effect is that of applying `myLayer` to the input region, then applying all the `otherLayers` to that result front-to-back in sequence.

### `myLayer.repeat(int count)`

Returns a new layer, whose effect is that of applying `myLayer` to the input region `count` times. (This is very useful on zoom layers.)

## `Layers`

This class contains some useful *static* functions when dealing with layers.

### `Layers.chain(Layer... otherLayer)`

Returns a new layer, whose effect is that of applying all of the layers in this array front-to-back in sequence on the input. `Layers.chain(first, then, last)` is the same as `first.then(next).then(last)` or `first.then(next, last)`. You can call whichever you prefer.

### `Layers.repeat(Layer layer, int count)`

The same as `layer.repeat(count)`. You can call whichever you prefer.