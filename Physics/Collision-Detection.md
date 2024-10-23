# Overview

# Separating Axis Theorem

# Optimizations

# The Terrain
By itself, the SAT only works for convex polygons.
However, our terrain is obviously concave.
To handle this with our existing collision detection architecture, we triangulate the terrain using the poly2tri library's constrained Delaunay triangulation.
Using triangles, all the collision detection methods above work as is.
Still, one important aspect to consider is the retrieval of the relevant parts $T_{cd}$ of the terrain and how to create a polygon as input for poly2tri from the line representation of the terrain.

In order to achieve this, we first compare the swept axis aligned bounding box $AABB_e$ of the entity with the axis aligned bounding boxes $AABB_{t_{i}}$ of the terrain sections $T_{i, cd}$. 
Here, we filter out the sections $T_{min, cd}$ and $T_{max, cd}$ as the first and last terrain sections $T_{i, cd}$ for which $AABB_{t_{i}}$ overlaps with $AABB_e$.
Then, we create a new polyline $Pl_{T,e}$ by combining all sections from $T_{min, cd}$ to $T_{max, cd}$ along the terrain:

$$Pl_{T,e} = (T_{min, cd}, T_{min + 1, cd}, \dots, T_{max - 1, cd}, T_{max, cd})$$

After that, we combine the hitboxes $AABB_e$ of the entity and $AABB_{PL_{T,e}}$ of the created polyline into a merged $AABB_{e, PL_{T,e}}$ that includes both of them and has an additional tolerance to each side.
Then, we project the first and last point of $Pl_{T,e}$ outwards onto $AABB_{e, PL_{T,e}}$ and add those points $p_{min}$ and $p_{max}$ to the start and end of $Pl_{T,e}$.
As a last step, we close the modified Polyline to a polygon $P_{T,e}$ by adding the corners $c_{min}, c_{min+1}, \dots, c_{max}$ of $AABB_{e, PL_{T,e}}$ in between $p_{max}$ and $p_{min}$ in clockwise order.

$$P_{T,e} = (p_{min}, T_{min, cd}, T_{min + 1, cd}, \dots, T_{max, cd}, p_{max}, c_{min}, c_{min + 1} \dots, c_{max})$$

The process of creating such a polygon for both normal terrain and in case of overhangs is illustrated in the following figure.

![TerrainPoly](uploads/951413a851b33dcd47c3535cb16afdf8/TerrainPoly.png)

## $\rightarrow$ See how collisions are resolved [here](Physics/Collision-Resolution).