## Purpose

This page aims to explain the technical details of the physics engine.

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

## Event Processor

The inputs are gathered once per frame, since the raylib library used for this task synchronizes the input in this way. However, the corresponding game events are still processed every time step. Events that are executed only once (e.g., pick item) are executed in the first step after the frame they were gathered in. Events that are executed repeatedly (e.g., movement in x-direction) are executed at every time step between two frames.

## Accelerator

## Collision Detector

## Collision Handler

## Positioner

## Destructor