## Purpose

This page aims to give an overview of the projects architecture.

## OOP

As a team, we decided to switch from the original implementation based on an Entity-Component-System and Flecs to an architecture following OOP principles.

The project is structured the following way:

### Input

* the InputHandler serves as an interface for the rest of the game classes from which the input operation of the user can be queried

### Game Entities

* there is a class for each game entity such as the player, Rock, Mountain, Monster, Item etc.
* all the items that need to be graphically represented, inherit from the base class RenderedEntity that specifies a position and rendering information

### Physics Engine

* the physics engine is responsible for changing the state of the game entities after the input is processed

### Renderer

### Output