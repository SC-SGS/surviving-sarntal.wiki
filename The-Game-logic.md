## Purpose

This page aims to explain the core functionality of the game.

## Goal of the game

The aim of the game is to achieve the highest possible score by surviving as long as possible in the Sarntal.

## The game loop

The game loop can be found in Game.cpp and runs as long as the window is open and the Hiker is still alive.

The game loop is structured into three phases:

1. handling and processing the input from the player (handled in InputHandler.cpp and EventProcessor.cpp) ([detailed information on how the input is handled](The%20Game%20logic/InputHandler))
2. processing the queued events -\> adapting the game state and game entities based on the player's input and in-game dynamics (handled in PhysicsEngine.cpp) ([detailed information on how the physics engine is composed](The%20Game%20logic/Physics%20Engine))
3. rendering the game/ drawing the current game state on the screen (processed in Render.cpp) [(detailed information about the renderer)](Visualisation%20and%20rendering)

## End of the game

As soon as the hiker gets killed (zero health points or falls behind the kill bar), an end screen is displayed.

Furthermore, the player can leave the game by pressing the esc key.