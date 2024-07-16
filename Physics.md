## Purpose

All changes to the state of the game world are performed by the [PhysicsEngine](https://gitlab-sim.informatik.uni-stuttgart.de/vezenkas/surviving-sarntal/-/blob/main/src/physics/PhysicsEngine.hpp?ref_type=heads), or more precisely, by the "physicists" it employs.

This page gives an overview of the theoretical foundations the physics simulation is based on. It aims to explain the simulation methodologies and mathematical formulas that are crucial in understanding the underlying physics.

##  Literature Review

A theoretical and physical approach to rigid body simulation is described by [Baraff](http://graphics.cs.cmu.edu/courses/15-869-F08/lec/14/notesg.pdf).
This is our primary reference for **Collision Handling**.

The most thorough practical guide to rigid body dynamics can be found in the [Box2D documentation](https://box2d.org/documentation_v3/index.html). We will implement the physics engine as a whole in a similar manner
In particular, we will implement a **broadphase** via [AABB-Tree](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=5524093) and then a **collision detection** using [MPR](https://www.diva-portal.org/smash/get/diva2:343820/FULLTEXT01.pdf) and something like [Speculative Contacts](https://www.cs.sjsu.edu/faculty/pollett/masters/Semesters/Spring12/josh/joshua_newth.pdf) to avoid a velocity cap.

Further possible reads include this [survey by Baraff](https://www.cs.cmu.edu/afs/cs/user/baraff/www/papers/eg93.pdf) and the following more practical guides: [thesis on real-time rigid-body simulation](https://cs.brown.edu/research/pubs/theses/ugrad/2003/ktegan.pdf), [tutorial 1](https://allenchou.net/2013/12/game-physics-motion-dynamics-fundamentals/), and [tutorial 2](https://code.tutsplus.com/series/how-to-create-a-custom-physics-engine--gamedev-12715).

Another valuable article about [rock spawning](https://pdf.sciencedirectassets.com/271421/1-s2.0-S0266352X20X00036/1-s2.0-S0266352X20300744/main.pdf?X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBAaCXVzLWVhc3QtMSJGMEQCIA6T5iKYBbO9H%2BRyPFdus%2BJEzQm1CZyro3EcivViqafCAiBTYEc0I1km4WNHDTSo7rIfe5NvqHeATH769QKR0VB26Sq8BQjZ%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAUaDDA1OTAwMzU0Njg2NSIMZnzqsVqzdcyzReflKpAFgqo%2Bj9kZ6D1cUpQRqVCzigFLYAFiEMGyLUSoQsz5mvZKqN%2FI5LH%2BH7YLM6HvqxyT5zVDA3XwsZRv5QG%2Fl8Cs6nJ14REZALMvYHSoX%2BlAYSjxcyY%2B108gwwqOE5v%2FF%2FXDtZ7yOorFdjRltzqIxHqJRS5BqETJsDcwfFs9xZMLHBMZqD5Vi5YiKb%2B61XHyy6mjY%2Bb73Zt6LvMEM1YQIgscCCs0zEVZ0QuDOrMH1BEFvxMnsdoOfoZtR2%2F5SxfzmbuApuS%2Fc660iNpIZQxMclgb2PMWzXw9t7Zxg5f%2BmWSodZOf11SIcAqdrll2i8HZZPnCGrewlFbAElOjGYIXLggQb9a%2BMLchrDBALy%2FoU%2BgGtI4m1LZPBqwR5zRGChs7%2FXiGr3rLr8Lv5oU6JMSaEJqLXKmuo2CYbxw4vlyn5UjPPo9Fz0%2FxwjbX3Jt6lLl2tNnzpJqoIuzdWjeTSuzwmIuaTNIxYzL0azqemVZb07zIfj5UE4TyFh7O3vXo2wqkZ17BwAPwuQ6YoCLNg09q7jkwvHrdHG69BfDkGbzDlKbcQ4uWr8OEcZ9x8efAMR61Xv6wgiomW476R%2BobNDrRANc3QtSvb1xFSCTjrZlSpmJpq89GWwDTY11KP2OWsU6UclVA%2Fl%2BEInLGxZ3sUu4yYGqNFwye14sXe9HWGHEpuPOLyHaIlTb4V10cIukLj1h3TAeccaC24FkHvU88GH1b%2FxsERl4PaehMcASZiRXUracS7VrrHt4Mdt2JfxuaNMlD3LBThzeqc1ULErpjpFMynOXT2%2FSpVju1xoWJoptNj0KbzffoU04S%2FAhPpLOlrfZWPJbjqpA6KQzdxYDd8ju%2FvT53kOPdKctSPUrmPm0GysVIrnkwpKLatAY6sgE%2BWy12nOjLO7labD0QiPXU%2Bhji8AyZ%2FbeLRngo47Ql%2B77oY0I7p1ho25E1ydCsP38NBG1ezXGPE90QICdRKKx0kuGL305LI7cHpX%2F3vi%2Fi6Aprx56krJRzekFfbV5doeFB1zad%2BfI410KNeS8M3hcKFFAKscpvApAkrBWmaC5lyps0pTtcUVle7v3EOsJEoBpTVhp4KnMzvjJWizhxdeotVP0PAKPAyfezvmAU9ONb6mga&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Date=20240716T161814Z&X-Amz-SignedHeaders=host&X-Amz-Expires=299&X-Amz-Credential=ASIAQ3PHCVTYV4HGWQU3%2F20240716%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Signature=0bc2838faf5e881756ef8852b40b5cbfbf7a087293c457a3a08c694389ec2b8f&hash=0c1a4f19f82082e3949867431fbf4d25449a302210e2e43108e2a8dfc9b3a846&host=68042c943591013ac2b2430a89b270f6af2c76d8dfd086a07176afe7c76c2c61&pii=S0266352X20300744&tid=spdf-d7f390d6-ae1b-4c87-89ea-45d321d1f2f1&sid=28a798bd30e138496f1aeb76db1e36c92bf6gxrqb&type=client&tsoh=d3d3LnNjaWVuY2VkaXJlY3QuY29t&ua=1e005f045151570b5c5556&rr=8a434e966a652c0c&cc=de).

## Rock physics

## Rock-Rock interaction

## Hiker-Rock interaction

## Rock-terrain interaction

## Implementation Details

How the physics are included in the game logic is further described here: [Physics Engine](The Game logic/Physics Engine)