objective: calculate the drag coefficient of a sphere and compare it to cited numbers

software: freecad and openfoam v13

sphere is 1 cm radius

fluid domain is a 50x50x50cm box



* made a sphere in freecad
* made a copy of a tutorial file (the cylinder file) and put it into a new project directory
* imported the .obj export (with parameterized surface, in mm) into the copy of the tutorial file, and made the triSurface file
* made copies of the blockMesh and the snappyHexMesh tutorial files (both were called pipe or something similar), and placed them into the project directory
* took the missing system files (that was found within the snappyHexMesh) and pasted them into the system file of the original tutorial file (now renamed sphere-sim)
* modified blockMeshDict to be a cube that was 50cm x 50cm x 50cm, and added the 3d parameters for Aref and diameter
* made the inlets and the outlets allow flow across the +x direction
* modified snappyHexMeshDict to reference sphere.obj, with scale 0.001mm because of the .obj save settings, and slightly higher cell resolution
* removed features content and refinement regions within snappyHexMeshDict because they referenced seemingly random files, so i deleted the contents beauce they caused problems (command wont run)
* loop of doing 'blockMesh' and 'snappyHexMesh -overwrite' and debugging
* finally have proper meshes that are okay (after using checkMesh)



* now to configure the config files
* i have found that in the boundary file within the mesh, there is an extra patch, walls and sphere, so i must rename some and add one extra to the u and p files.
* i made the walls and sphere impenetrable, and left the inlet and outlet unchanged, as they were already configured
* physicalProperties was already configured properly, and it contains viscosity, so ill change it whenever i need to for future sims
* determined what kind of simulation ill use based off my parameters
* my fluid inlet velocity is 1m/s, the fluid viscosity is 0.000015 m^2/s (because its air), and the greatest length perpendicular to the flow is 2cm, as it is a sphere that is has r=1cm
* this means that Re = (1m/s)(0.02m)/(0.000015m^2/s) = 1333.333... (for how many sig digs openFOAM is accurate to)
* this means the inertial forces are fairly dominant, so it will not be laminar (vorticies)
* however, i will run both laminar and RAS to see which one is better, to test for the actual simulations later. i will change the simulation type of momentumTransport to RAS for the second attempt, and leave the first attempt laminar



* ddtSchemes is set to steadyState, which means d/dt=0, which means nothing ever changes with respect to time (find an solution frozen in time)
* Euler is just normal euler's method of numeric approximation of differential equations, with accuracy up to df/dt (first order, time dependant)
* backwards needs a third time step to approximate concavity, raching accuracy of up to d^2f/dt^2 (second order, time dependant)
* ill use backwards



* gradschemes



* divschemes is set default to none, as they are "fundementally different" which i am assuming means that this tutorial doesn't have anything to do with this, and therefore i will not set it to anything else for now



* laplacian schemes are determined by orthogonality, or how well they align with the adjacent cell walls. i wanted to check orthagonality through checkMesh, but came up with an error. i found that a varible name i changed was used in the forcecoeffsincompressible, and changed it. max non-orthogonality is \~47 deg, and the average is \~1.72 deg. i then ran a check for all geometries and it failed 2 tests, then i made it write surfaces using -allGeometry and -writeSurfaces, and got some vtk files. these can be opened in paraview. one of them is a weird cloud of squares, and others are just random faces that are faced weirdly. comparing it to a case.foam, they are weird geometrical protrusions or artifacts of the edge of the sphere, and not a part of the sphere itself. and the lowqualitytetfaces are a weird ring of cubes
* it has revealed some problems with my mesh. i will investigate next time (i will delete this)
* i have refined snappy, and got the EXACT SAME PROBLEM, i will be testing whether or not further refinement is necessary once i attempt the fluid flow simulation



* interpolation schemes are almost always linear, so i am not changing it, as this is very very unlikely to be an exception



* i believe that the other things within the fvSchemes relate to the actual solver itself, and since it was already configured to be an incompressible flow solver, as it relates to gradients and Laplacians, it would better be left alone, as changing the solver from transient to not transient within this file is a matter of changing ddtschemes



* fvsolution already has logic set up for transient and steady state solutions within the incompressiblefluids solver, and i think it should not be touched as it is already set up.
* controldict has the solution model: incompressiblefluid, and the timestep settings, with start+end points, and deltat variables. i have changed both to be better suited for the model.



* now to run the file. https://www.gnu.org/software/bash/manual/html\_node/Redirections.html says that i need to add 2>\&1 to the file, to log any errors to the file that the regular output goes, and https://doc.cfd.direct/openfoam/user-guide-v13/running-applications says i need to add a filename foamRun > log \&, where log is the designated log file, which ill name sphere-sim-log.txt. https://www.gnu.org/software/bash/manual/html\_node/Lists.html?utm\_source=chatgpt.com says i also need to add \& at the end to run it in the background
* i will now run it once and see what happens



* OKAY it is only using 5% of my cpu, and likely only one processor because i haven't run parallel, so i need to do that or it will take 9 days to complete. as ExecutionTime = 286.99785s  ClockTime = 287s  Time = 0.0072s.
* i will now kill it



* now i have to make an decomposepardict or something to run -parallel
* ill use foamget from https://doc.cfd.direct/openfoam/user-guide-v13/running-applications-parallel to get an example, and modify it
* i will use the scotch method of decomposition, because it does every geometry thing automatically for me, which means less set-up
* i modified so that openfoam uses 16 processors instead of 1, and i generated the dicts using decomposePar -force
* time to run mpirun -np 16 foamRun -parallel > sphere-sim-parallel-log-np16.log 2>\&1 \&, as i need to use mpirun -np 16 because of https://doc.cfd.direct/openfoam/user-guide-v13/running-applications-parallel saying that -np is followed by number of processors, and the rest of the foamrun command is in the next argument, with -parallel at the end.  
mpirun --hostfile <machines> -np <nProcs> <foamExec> <otherArgs> -parallel > log \&



* REMEMBER np = 16. if you want to change this, remember to delete all the processor directories and run decomposePar -force after setting up the decomposeParDict file, i said it in the commit



* i just realized that i forgot to change the patch from cylinder to sphere in forcesIncompressible, which caused all the forces listed to be fill of zeroes. but not to worry. https://doc.cfd.direct/openfoam/user-guide-v13/post-processing-functionality (7.3.3) has a list with the .dat name included, and https://cpp.openfoam.org/v13/foamPostProcess\_8C.html says that i can run foamPostProcess -func to execute it again. ill delete the garbage data file and try that
* i realized that i cant do that when my simulation is deconstructed, and since i do not have the disc space required to reconstruct it, there is nothing i can do, but no worries. forces incompressible would state the pressure and viscous force and moment, which i do not need for my drag coefficient experiment, because forceCoeffs.dat already has Cd
* i will now need to somehow plot Cd with respect to time and find the average and range







