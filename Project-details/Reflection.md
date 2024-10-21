This page aims to reflect the progress after having finished the bachelor's research project.

## Transformation of the original game

The original game **“Surviving Sarntal”** was created within a few days at the **“Ferienakademie 2023”**. In this project, we refactor the original game significantly. Therefore, our version of Surviving Sarntal and the original version differ in various ways.

### ECS vs. OOP

The original game is based on the Entity-Component-System (ECS) using Flecs [flecs_library]. As a team, we decided to alter the project's fundamental architecture from relying on the ECS to an object-oriented programming (OOP) approach. Given our familiarity with OOP, we concluded that transitioning from ECS to OOP would allow us to create a codebase that could be more easily comprehended, expanded, and maintained by our team.

### Transformation of Graphics

During the development process of the new version of the game, we decided that a complete reworking of the game's graphics was necessary. New and creative graphical elements were created for all aspects of the game, including the entities, terrain, and background, and were integrated into the rendering phase of the game.

**Old game:**
![old_game](uploads/1a2cfd8d80c86e35b54e677b1817f203/old_game.jpeg)

**New game:**
![new_game](uploads/0167f33a5e8adc38ebd8d8fcbf1e4f3b/new_game.png){width=2560 height=1440}

### Addition of a Game Menu

As a new feature, we include a game menu. A start menu is shown once the game has been initiated, allowing the user to access instructions, modify settings, or begin the gameplay. An end screen appears after the hiker has died, which enables them to start another round of gameplay. We also add a pause screen, giving the user options to go back to the main menu or continue the game.

### Modular Architecture

As part of the software engineering aspect of the project, we designed a modular game architecture that provides several key benefits:

- **Ease of Maintenance:** Since components such as rendering, physics, and spawning are isolated from each other, it is easier to modify, debug, or upgrade parts of the game without introducing side effects.
- **Maintainability:** New features or game elements (e.g., new items, enemies, or gameplay mechanics) can be added by extending existing systems without requiring significant changes to the core architecture.
- **Testing and Debugging:** We added multiple features for developers, such as a debug view (Figure 3) and a developer mode of the game that allows the running of predefined test cases.
- **New Terrain:** We extended our modular design to the terrain by creating a completely new class structure that allows for different terrains with various features to be added.

This modular structure enables the development team to build complex systems in a more controlled and efficient manner, leading to a highly extensible and maintainable game.

## Conclusion

The original Surviving Sarntal was developed during the Ferienakademie 2023 as a proof of concept under heavy time contraints but suffered from issues with code maintainability, extensibility, and readability due to its reliance on the flecs framework.
To address these, we re-implemented the game using object-oriented programming (OOP), which provided greater flexibility and improved code organization. 
Although adapting from an entity-component system (ECS) to OOP required significant refactoring, including redesigning the game loop, the new architecture, while less performant than Flecs, is far more modular and maintainable, easing future development.

Designing our own physics engine was another pivotal aspect of the rework. 
The initial implementation handled simple collisions with basic circular objects and a piecewise linear terrain.
Our custom physics engine supports arbitrary convex polygons, which allowed us to introduce richer game mechanics and interactions. 
Though this increased the complexity of collision detection algorithms, our performance benchmarks show the engine is capable of handling a sufficiently large number of entities without significant performance degradation. 
However, future versions may require optimization for handling larger, more dynamic environments.

In addition to technical improvements, we reworked the terrain system by incorporating two-dimensional splines, offering a more challenging and visually engaging landscape. 
This change, coupled with the introduction of new mechanics like terrain fall-off and item interaction, has drastically enhanced the gameplay experience. 
The rework of audio and graphics has further transformed the original idea for the game into an actual enjoyable and immersive game. 

In conclusion, the rework of Surviving Sarntal resulted in a more modular, maintainable, and engaging game. 
We applied core software engineering principles and best practices throughout the development process, ensuring high code quality while vastly improving user experience. 
