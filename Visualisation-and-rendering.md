## Purpose

This page gives an overview of the visual aspects and the rendering of the game.

## Renderer Overview

The Renderer is a crucial component responsible for drawing the game's visual elements on the screen. It manages the rendering of the game's background, entities, and various UI components like the inventory and health bar.

### Core Functions

The Renderer has several core functions:

- **draw**: This is the main rendering function called by the game loop. It handles all the necessary steps to illustrate the game scene.
- **renderBackground**: Draws the game's background.
- **renderEntities**: Draws all game entities including the hiker, rocks, monster, and mountain.
- **debugRenderEntities**: Renders entities in debug mode, showing hitboxes and other debug information.
- **renderInventory**: Displays the player's inventory.
- **renderHealthBar**: Shows the player's health bar.
- **renderScore**: Displays the player's score.

### Entity Rendering

Entities in the game, such as the hiker, rocks, and monsters, inherit from `RenderedEntity`. Each entity provides `RenderInformation`, which includes texture details and position. The Renderer uses this information to draw each entity at the correct location on the screen.

### Debug Mode

The Renderer supports a debug mode, which can be toggled by pressing "p". In debug mode:

- Entities are rendered with their hitboxes.
- The mountain is drawn as a line.
- Additional debug information is shown, such as the position of items and collision boxes.

### Camera

The camera is set up to follow the hiker as they move up the mountain. It adjusts its position based on the hiker's location to ensure the hiker is always centered in the view.

### Zoom and Scaling

The Renderer calculates the appropriate zoom level and visible area based on the game's world dimensions and the screen size. This ensures that the entire game world fits well within the screen.

### Animation

The Renderer also handles animations for entities with multiple frames, such as the hiker walking or rocks exploding. It advances frames based on time and renders the current frame.

### Rendering Order

The Renderer draws elements in a specific order to ensure proper layering:

1. Background
2. Entities (hiker, rocks, monster, mountain)
3. UI elements (inventory, health bar, score)

### Example Code (Do Not Include Directly)

To understand how these components work together, refer to the Renderer class implementation in the provided code. This includes the setup of the camera, rendering of entities, and handling of debug mode.

## Conclusion

The Renderer is a vital part of the game's visual presentation, ensuring all elements are drawn correctly and efficiently. By

managing the rendering process, the Renderer provides a seamless and visually appealing experience for the player as they navigate the mountain and evade falling rocks.