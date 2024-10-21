---
title: Spawning and Destruction
---
## Purpose

This page aims to explain the implementation details of the spawning and destruction process.

## Item spawning

Items are spawned by the ItemSpawner.

### Spawn Time Determination

The \`ItemSpawner\` class determines the next spawn time by generating a random interval between 2 and 10 seconds, this can be changed in the configuration. This interval is added to the current game time to set \`nextSpawnTime\`. The spawn time is updated after each item is spawned.

### Item Type Determination

The item type to be spawned is selected based on predefined spawn weights. Each item type has a spawn weight, and a random number between 1 and the sum of all spawn weights is generated. This random number is used to select an item type, with higher-weighted items being more likely to be chosen

### Item Spawn Position Determination

The item spawn position is selected based on the current maximum x position plus an offset so that the spawning happens off camera. The height of the spawn position is determined as an offset of the mountain height at the set position. The offset is a random number from a given range that can be configured in the configuration.

## Rock spawning

Different types of rocks (e.g. snow/ ice/ lava/ crystal rock) are continuously spawned and propelled through the air.
In order to guarantee the randomness of the generated polygons, it is first necessary to generate a random set of points within a specified radius.
This is followed by the application of Andrew's monotone chain algorithm, which is used to determine the convex hull of the set of points.
The convex hull represents the vertices of the generated polygon.
New terrain is also generated concurrently once the player approaches the end of the curernt biome.

## Destruction

At the end of a physics update, rocks that have left the scope of the world or hit the hiker are destroyed and removed.
Similarly, old biomes are destructed.
This garbage collection ensures a consistent performance no matter how long the game runs.  