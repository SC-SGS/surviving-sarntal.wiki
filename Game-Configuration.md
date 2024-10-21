---
title: Game Configuration
---
## Purpose

This page aims to give an overview of the implementation of the game elements.

## Items

Items are loaded from the configuration. Each item has the following configurable parameters:

```yaml
itemName:
    type-id: 0
    autoCollect: true
    useOnPickUp: false
    dropOnUse: true
    spawn-weight: 2
```

* `itemType` determines the type of the item.
* `autoCollect` determines if the item should be automatically collect once the hiker comes in range of the item and can pick it up.
* `useOnPickUp` determines if the item is used automatically once it has been picked up.
* `dropOnUse` determines if the item should be removed from the inventory once the item has been used.
* `spawn-weight` determines the weight that will be considered when items are being spawned. See Spawning Items for more information.