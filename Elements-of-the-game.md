## Purpose

This page aims to give an overview of the elements/entities occurring in the game.

## Player

The player (a hiker) is controlled by the user of the game. The state of the player is indicated by a health bar. Once the player loses all their health points, the player dies and the game ends.

The hiker has the following functionalities:

* move to left/ right (MOVING state)
* jump and double jump within 1,5 seconds after the first jump (IN_AIR state)
* crouching (CROUCHING state)
* collecting items, dropping items

How to control the player is explained here: [Controls](https://gitlab-sim.informatik.uni-stuttgart.de/vezenkas/surviving-sarntal/-/wikis/Controls).

## Monster/ Killbar

The monster positioned at the left border of the screen continuously moves while trying to catch the player. Once the monster reaches the player, the player is killed and the game is over.

## Items and inventory

There are items spawning during the course of the game. There are three types of items that can help the player:

* **Kaiserschmarrn:** After eating the delicious Kaiserschmarren, the player regains health points.
* **Coin:** When the player collects a coin, the coin score is increased.
* **Duck:** When the player collects a duck, a fun sound occurs.

The items collected by the player are stored in an inventory. The player can switch between the items in the inventory and use select them for use.

## Rocks

At the right end of the screen, new rocks are continuously created that fly through the air. When a player is hit by a rock, the health points decrease.

There are different rock spawning phases depending on how far the player has advanced.

A detailed explanation of the rock physics can be found here: [Physics](Physics).

## Mountain

During the game, the player has to climb over a mountain terrain.

A detailed explanation of the mountain generation can be found here: [Mountain](elements-of-the-game/Mountain)

## Game score

The further the player progresses in the game without being killed, the higher the score achieved.

## Coin score

There is a coin score showing the amount of coins the player has collected. When the hiker picks up a coin, the coin score is increased.

## World

Our game includes a "World" class that contains instances of all entities.

## Implementation details

We introduced a base class "RenderedEntity" from which all the entity classes inherit that have to be rendered during the game execution. This class includes a position and detailed render information.

We also decided to introduce a "Singleton" class. Elements such as the monster, the world and the mountain inherit from that singleton class, so that only one instance of the mentioned classes can be created.