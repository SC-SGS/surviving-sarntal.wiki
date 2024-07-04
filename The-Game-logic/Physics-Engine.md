## Purpose

This page aims to explain the functionality of the physics engine.

## Time accumulation

## One Physics engine time step

In one time step of the physics engine, the following update steps are executed in the following order

1. spawners are executed
2. user inputs are processed
3. entities are accelerated
4. collisions are detected
5. collisions are handled
6. positions of entities are updated
7. unnecessary elements are destroyed

## Spawner

* generates new chunks of the mountain
* spawns rocks and items randomly

Detailed information about the spawning can be found here: [Spawning](The-Game-logic/Physics-Engine/Spawning)

## Event Processor

* performs game events (that were created based on the user inputs) and adapts the state of the hiker and inventory based on the player's input
* includes hiker crouching, jumping, picking up/ dropping/ using/ switching items, moving in x-direction

Note: The inputs are gathered once per frame, since the raylib library used for this task synchronizes the input in this way. However, the corresponding game events are still processed every time step. Events that are executed only once (e.g., pick item) are executed in the first step after the frame they were gathered in. Events that are executed repeatedly (e.g., movement in x-direction) are executed at every time step between two frames.

## Accelerator

* updates velocities of hiker and the rocks based on gravitational forces
* updates direction of the hiker (moving left or right)

## Collision Detector

* checks if hiker is hit by a rock
* checks if rocks have collided

## Collision Handler

* adapts hiker state when the hiker and a rock collide
* adapts rock state when rock collides with the terrain (mountain)
* adapts rock states when rocks collide with each other

## Positioner

* updates position of world border (visible part of the world)
* updates monster position (continuous movement in x direction)
* updates rock position based on rock velocity
* updates hiker position

## Destructor

* destructs items and rocks when they fall behind the world border, so that they are no longer visible
* destructs mountain that is no longer visible