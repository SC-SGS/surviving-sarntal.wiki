## Purpose

All changes to the state of the game world are performed by the [PhysicsEngine](https://gitlab-sim.informatik.uni-stuttgart.de/vezenkas/surviving-sarntal/-/blob/main/src/physics/PhysicsEngine.hpp?ref_type=heads), or more precisely, by the "physicists" it employs.

This page gives an overview of the theoretical foundations the physics simulation is based on. It aims to explain the simulation methodologies and mathematical formulas that are crucial in understanding the underlying physics.

##  Literature Review

A theoretical and physical approach to rigid body simulation is described by [Baraff](http://graphics.cs.cmu.edu/courses/15-869-F08/lec/14/notesg.pdf).
This is our primary reference for **Collision Handling**.

The most thorough practical guide to rigid body dynamics can be found in the [Box2D documentation](https://box2d.org/documentation_v3/index.html). We will implement the physics engine as a whole in a similar manner
In particular, we will implement a **broadphase** via [AABB-Tree](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=5524093) and then a **collision detection** using [MPR](https://www.diva-portal.org/smash/get/diva2:343820/FULLTEXT01.pdf) ([here](https://gaoyichao.com/Xiaotu//papers/Game%20Programming%20Gems%207.pdf) is the original, pp. 165-178). and something like [Speculative Contacts](https://www.cs.sjsu.edu/faculty/pollett/masters/Semesters/Spring12/josh/joshua_newth.pdf) to avoid a velocity cap.

Further possible reads include this [survey by Baraff](https://www.cs.cmu.edu/afs/cs/user/baraff/www/papers/eg93.pdf) and the following more practical guides: [thesis on real-time rigid-body simulation](https://cs.brown.edu/research/pubs/theses/ugrad/2003/ktegan.pdf), [tutorial 1](https://allenchou.net/2013/12/game-physics-motion-dynamics-fundamentals/), and [tutorial 2](https://code.tutsplus.com/series/how-to-create-a-custom-physics-engine--gamedev-12715).

Another valuable article about [rock spawning](https://www.sciencedirect.com/science/article/pii/S0266352X20300744?ref=pdf_download&fr=RR-2&rr=8a437b4a3ef92c0c).

## Rock physics

## Rock-Rock interaction

## Hiker-Rock interaction

## Rock-terrain interaction

## Implementation Details

How the physics are included in the game logic is further described here: [Physics Engine](The Game logic/Physics Engine)