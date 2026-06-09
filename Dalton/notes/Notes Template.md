# SAT (Separating Axis Theorem)

Source:
Game Physics Engine Development
Chapter 8

Idea:
Two convex polygons do not collide if there exists an axis where their projections do not intersect.

Implementation:
1. Get normals
2. Project vertices
3. Compare intervals

Related:
- GJK
- EPA
- OBB Collision