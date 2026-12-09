Mesh Creation



5.1 Mesh Description

* openfoam turns a shape into discreet "cells"
* cells are basically a 2d polygon facing any direction in 3d space
* the points on a cell are described by one vector per point, and the face can be described with the normal vector (showing its direction)
* an edge is the line between two points of a cell
* edges must be used by exactly two faces of a cell, all the normal face vectors must sum to zero, and cannot overlap



5.3 Mesh boundary

* i think this is for approximation of sine boundaries or other weird geometry restrictions, i think i can skip it because i want a box boundary



5.4 blockMesh

* i can describe vertices using a list called "vertices" with three numbers per entry (x y z), with each point in the list having its own index number
* convertToMeters is a conversion factor for all the numbers (value 0.001 = mm, value 1 = m)
* you can define edges with arcs and other shapes, but i want a giant cube, so i can ignore this or only use "line"
* blocks can be defined using the vertex numbers, the amount of cells in each firection, and the cell expansion ratios



5.5 snappyHexMesh

* i think i just need to find a tutorial file, then copy and modify it to get my new file that can be used
* I just realized that the user guide does not say how use snappyhexmesh, just how it works and what the parameters mean
* the file just has the generation params, which i will not touch for now
* insidepoint needs to be inbetween the boundaries of the fluid and the object





4.2 Dimensions (within p and U)

* the dimensions within the files, with the numbers being an array, with \[].
* the values in such are represented in a specific order, being mass (kg), length (m), time (s), temperature (K), quantity (mol), current (A), and luminous intensity (cd) in that order
* within the U file, it looks something like \[0 1 -1 0 0 0 0], with m and s being filled. these are the exponents for each, being m/s, or m^1\*s^-1
* the p file has \[0 2 -2 0 0 0 0], meaning m^2/s^2, or m^2\*s^-2
* this is to define units within other config files





Boundary fields (within p and U)

* noSlip: https://doc.openfoam.com/2312/tools/processing/boundary-conditions/rtm/derived/wall/noSlip/?utm\_source=chatgpt.com
* sets fluid velocity to zero at the surface
* zeroGradient: https://doc.cfd.direct/openfoam/user-guide-v13/basic-boundary-conditions#x36-1970006.3
* in U's case, it means that the normal gradient is zero, meaning that the fluid will not phase through the wall, which is supposed to be solid
* for p's case, it is merely a continuation of the condition that the fluid is incompressible, just for the boundaries





physicalProperties:

* transportModel: seeing that it is Newtonian, it seems quite self-explanatory. this means that the fluid is a Newtonian fluid, not something weird like ooblek or something
* nu: literally the kinematic viscosity, looking up air's viscosity, it is 0.000015 m^2/s



momentumTransport:

* pick between laminar, RAS and LAS depending on the Reynold's number, what you want from the simulation (laminar, laminar approximations, or full simulations)
* I believe the file is set up for all three already, so i think you can just pick, but i am just assuming



fvSchemes:

* ddtSchemes is if you want the solution to be time-dependant, or steadyState, with steadyState being best for laminar simulations
* 

