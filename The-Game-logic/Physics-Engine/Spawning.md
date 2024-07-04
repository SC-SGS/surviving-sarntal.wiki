## Purpose

This page aims to explain the implementation details of the spawning process.

## Item spawning

Items are spawned by the ItemSpawner.

### Spawn Time Determination

The \`ItemSpawner\` class determines the next spawn time by generating a random interval between 2 and 10 seconds, this can be changed in the configuration. This interval is added to the current game time to set \`nextSpawnTime\`. The spawn time is updated after each item is spawned.

### Item Type Determination

The item type to be spawned is selected based on predefined spawn weights. Each item type has a spawn weight, and a random number between 1 and the sum of all spawn weights is generated. This random number is used to select an item type, with higher-weighted items being more likely to be chosen

### Item Spawn Position Determination

The item spawn position is selected based on the current maximum x position plus an offset so that the spawning happens off camera. The height of the spawn position is determined as an offset of the mountain height at the set position. The offset is a random number from a given range that can be configured in the configuration.

## Rock spawning