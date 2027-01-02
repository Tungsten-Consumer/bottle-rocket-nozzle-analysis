I see that you have clicked onto the project lore. Wise choice. This serves as an informal journal detailing everything I feel like writing down. This will genuinely be a heterogenous and highly viscous liquid in a deep pot, served on a rusty plate via soup ladle. In other words, this will be slop, in all that the word entails. Have fun reading this. There will be no grammar or spelling conventions from here on.



**2026-11-10 (Day 1)**

day one, brick by brick.



learnt the basics of GitHub. i must later fill in formal descriptions of all the files within the README.md: make them short and concise, as i will make them more substantial when necessary.



i must start learning how to use openFOAM, pick a cad software (like fusion or onshape or blender), and an analysis software (probably open source like wolfram, or something like MATLAB that is paid), and continue learning math and physics, as i need pdes to understand openFOAM, and i need knowledge and intuition of fluid dynamics to explain what is going on. i must also balance schoolwork and extracurriculars like sat and ap, while maintaining regular commitments to this.



i also need to write down everything from math and physics that is relevant to this, like the simplified navier stokes, drag (pde), mass flow rate, vector calc operations (div, curl, laplacian), theorems (greens stokes gauss), fourier, taylor, regular calc, multivariable calc, odes (separable, eulers, laplace transforms) etc. etc.





**2026-11-11 (Day 2)**

i got a lil bit done i guess. nothing really of note happened today.

other than realizing the superiority of .md files over .txt files for formatting withing GitHub, dayum it looks so much better, it isn't a pain to scroll to the side anymore



i now know how openfoam works i think. i think what it does is it takes your cad file (bottle rocket model) it slices it into discreet planes, only the surface though, because the volume is irrelevant. it then calculates tensors (by setting boundary conditions and initial conditions: like velocity of the gas, viscosity, and other variables) and sums them up and creates a small dt (delta time) with the sum of forces, then continues on after, creating small finite frames of time. after the simulation, it can either empirically tell me the drag coefficient, or even better, tell me the drag force itself over time based off its trajectory or something (i haven't a clue, this is just my intuition), then i can plug in the data using a simple script on MATLAB or some other software and get my predicted trajectory.



I also need to use simplefoam or whatever its called because i need incompressible flow that is also turbulent



i also heard from my science teacher that navier stokes are an utter pain in the rear to solve by hand, so i aint doing that, hence openfoam and using the incompressible simplified version (because water and compressed air is practically incompressible flow)



i will need to learn more about the formulas required to undertake this project, and list them within the reference sheet before i create my hypothesis. i should also create test cfd files and test openfoam simulations to figure out how the tool works. i will also have to see if i can procure a student licence for matlab if such a liscence exists, preferably if it was free.



ALWAYS USE MD FILES FOR ACTAL PARAGRAPHS AND STUFF FROM NOW ON



matlab may be out of my budget range.



scilab, Julia, python, gnuoctave may be alternatives





**2026-11-13 (Day 3)**

attempting openfoam tests on a sphere, then deriving the drag coefficient, then comparing it to someone else's result... sounds like an incredible plan



i have written down what i think i need to know to generate more meshes for future attempts, as ill need many meshes for nozzle simulations. i also now know that blockMesh needs to be created using coding, as it is simple to define a cube, and the boundaries (because boundaries do not need to be complex). snappyHexMesh needs an .obj file, and takes a few minutes to generate a polyMesh file. i now need to change the actual setup conditions with the files physicalProperties, momentumTransport, 0/U, 0/p, system/controlDict, system/fvSchemes, system/fvSolution, system/forceCoeffsIncompressible; and then i need to format the other 0 files for turbulence, like 0/k, 0/omega, 0/epsilon, and 0/nut.



debugging the blockMeshDict and the snappyHexMeshDict was a bit of a pain, but that is to be expected. ill also have to read more of the openfoam v13 user manual to find the stuff that is needed to be modified for these files. i will also have to learn more equations, like the viscosity equations, what the Reynolds number is used for, and the variables in the drag equation, so i can later sub in them onve i obtain the drag force for my sphere.



doing this also gives me a reusable framework for the actual bottle rocket, and it's drag, plus it will later give me some initial conditions to actually run some more simulations on nozzles and bottle rockets with potentially oblique directions, and it will give me understanding of the OpenFOAM machinery, allowing my to simulate actual thrust of the bottle rocket, and using both the thrust and the drag forces to plot a trajectory on jupyterlab and python.



oh yeah and use 'cd \~/openfoam-cases/sphere/sphere-sim' on ubuntu to get right back to the proper directory





**2026-11-14 (Day 4)**

i went to the uoft openhouse and i have learned many insights (shoutout to all the people i talked to). how I can simulate a bottle rocket's thrust is by creating a boxmesh of the interior of the bottle rocket with the nozzle included, either having it flow outward into an outlet at the edge of the thrust. The inlet flow velocity will be determined by the pressure inside of the bottle rocket pushing out the water, and i need to the calculate the thrust force. i can also then run multiple separate simulations for each dt, or change the inlet velocity based off a set of data representing the change of fluid inlet velocity from the changing internal pressure (as the pressure lowers as more water gets pushed out). for the actual data collection, i could switch to onshape or Autodesk fusion for cad modelling, and also use openrocket to model the bottle rocket's trajectory. then for the measurement hardware, i can create some custom pcb chip (printed circuit board) creted on kiCAD to attach an IMU (inertial measurement unit), a barometer and a magnetometer to get acceleration, height and orientation to then model the actual trajectory to compare to the software simulations. these components need to be surface-mount-devices on the printed chip so i can make it super small and compact, with a way to store the measurements on a microsd for onsite recovery. i also need to make several copies in the case of breakage, and i also need to have several copies of the components for multiple iterations in the case of failure. i can get these components on digikey or mouser electronics. i can get a custom pcb at rlx solutions. i also need to consolidate ode knowledge, and potentially tackle pdes during this project to gain a better understanding and intuition on the results i am gathering.





**2026-11-23 (Day 5)**

sorry for the week long hiatus, i was managing school work and a delayed sat test, but now i should be back (i hope)



i have downloaded git for windows and im getting git lfs to store some showcase videos, so the repository doesn't become ridiculously large. i gotta learn how to use this too. first i gotta open git bash with the repository file, then install git lfs, then generate an attributes folder, commit, then commit the video. i created the video using paraview and the parafoam command. now i can actually start working on actually getting the simulation running, and i can get started on the actual project instead of this testrun. I think what ill do is make a certain amount of nozzles, only changing the final width of the mouth of the nozzle, with half - 0.5 being smaller than the mouth of the bottle, half - 0.5 being larger than the mouth of the bottle (opening up), and one being the exact width of the bottle. I will also try to make each nozzle the exact same weight, to be a control variable. i will have time to work on the boundary conditions and other config files the next day, hopefully tomorrow.





**2026-11-25 (Day 6)**

to create the simulations for the interior of the bottle rocket, i will need to learn how to use arcs to create a cylinder sorta shape with changing radii, with it curving in and out, also using the arcs within the blockmesh defined. i could use sets of four vertices, each corresponding to each change in radius. once i complete one, all i have to change is the width of the last set of verticies, corresponding to a larger mouth of the nozzle. this radius of the mouth of the nozzle is the currently planned independent variable, with control varibles being: the shape of the rocket, the mass of the rocket, the pressure of the air in the rocket, the amount of water within the rocket, the mass of the nozzle, the length of the nozzle. the planned independent variables will be the average trajectory height of the rocket, the range of that, the distance the rocket travelled, the range of that, and an analysis of the trajectory that the rocket travelled, which will be for determining predictability and stability qualitatively until i find out a way to do it quantitatively.

and its been a week of setup and thinking just to get the mesh of a sphere in a cube, i sure hope making all the other rocket meshes will be easy after i make the base test project



i think i could also do some analysis on how the drag force breaks down when the air flows on the bottle rocket. what i will do is test it on several different oblique angles at a uniform distance apart, to construct an arbitrary function of the drag force components based off the angle of the rocket against the movement of the wind, and stuff that into the function that i will use to predict the flight path. i will also use the force data from the simulations at different times and pressures and sub those into the net force function to determine flight trajectory. i will also need a function that relates mass of the rocket to time too, which will also be used in the fluid sims to determine the force.



i like the r=1cm sphere, i hope it actually works for one. i really need to figure out the config files somehow.



**2026-11-29 (Day 7)**

i have started on the config files, and after looking, it isn't too too bad. this is a good sign for the other config files, and hopefully i can try the fluid solver soon enough.



i also never have to config most of the files later, as i would already know what i am doing, and i can just tweak/alter some of the files to how i need it, especially after i config the internal rocket meshes and conditions. i have also learnt of the existence of potential interactions between two separate fluids, with gravity being an extra feature i can put in sims, as there exists some dam break scenario within the tutorial, as shown within the user guide. this means i can do a more wholistic simulation of a bottle rocket, where the water and the air interacts with eachother, with gravity influencing it too, but thats if i attempt something like that, which i have yet to decide on.



ill do some more configuring next time





**2026-12-06 (technically also 2026-12-07) (Day 8)**

i have a new design that i want to try for the bottle rocket launcher, where instead of the o-ring being on the interior of the mouth, it is on the outside of the bottle, with the pipe being approximately the width of the full bottle itself. the height will be up to about half way, enough to secure the bottle in place but not cause unnecessary collisions, and enough to fill it. the main holder will be a cylindrical container with a sealed floor, with water filled up to the water line. how i will insert the air is through a small and thin tube that goes just past the mouth of the bottle. it is not attached to the bottle, but fixed to the bottom of the launcher container. this is to build the pressure within the bottle. also to prevent the water from being displaced by the air, the o-ring needs to be airtight, and to prevent having air pockets causing problems, the o-ring should be on the water level or below, no air pockets other than the one in the bottle. the small air pipe will be attached to some pump, either the electrical one that i have, or a bike pump. the attachment will be on top to secure the rocket in place until launch. there will be 2-4 prongs that put pressure from above onto the rocket. the rocket nosecone will be 3d-printed, with some ledges for these prongs to go on to. this will all be for custom diameters for the nozzle, especially the smaller ones. also i realized that larger diameters may not have too much of an effect, as a water stream doesn't really expand all too much, other than Bernoulli's law or something. therefore i should have only one larger-than-mouth nozzle, and one size-of-mouth nozzle.





**2026-12-08 (Day 9)**

i have done more config configuration, with momentumTransport being finished, along with a variable modification in forceCoeffsIncompressible. however, i have uncovered a potentially critical problem, that i currently do know the magnitude of severity, as even though the sphere mesh did pass the basic test, i did a more detailed checkmesh after i tried to measure orthogonality og the mesh for laplacianschemes, and it failed two checks. i had openfoam make some vtk files and opened them in paraview, and i found some weird artifacts on the surface and surrounding the sphere, where the concavecells lowkey remind me of the minecraft conduit. this may be potentially serious, and i am considering regenerating the mesh with much tighter restrictions, as the given ones do not seem to be sufficient. now i have to figure out how to make git lfs store my actual model files, so i can outline the artifacts and show the exact model that was generated. these files are ginormous by the way. while i go and understand what the actual heck is going on, i will continue with some file configuration, like fvsolution, and forcecoeffsincompressible, and hopefully get those ready while i fix my model so i can continue with fvschemes.



HOWEVER there is one silver lining, because the boundary from the blockmesh seems to have zero problems, which means that it seems like setting up boundaries will be much easier, and therefore setting up the interior of the bottle rocket as a set of these boundaries. but this may also imply that finding the drag of the bottle rocket geometry may be a gigantic headache, but i might just rotate the wind tunnel about the rocket, rather than generating a new model for every tested angle. this is for me to figure out lift and drag forces when the bottle is on an angle.





**2026-12-14 (Day 10)**

i have found that refining the sphere mesh does nothing to solve the actual weird highlighter protrusions that the allgeometry check of the meshcheck function did. around the same amount of cells in proportion were acting all weird, and i found four weird mounds on the sphere, and i also found ripples across the new sphere. i changes some of the snappyhexmesh config file to get a higher-quality sphere, but it seemed to have done nothing useful. i will now attempt to justify not doing anything. around 0.3% of the cells are acting weird, with only like 40-ish cells out of millions being the actual protrusions. the main point being that the cast majority of the cells are perfectly usable, and a very small amount of cells will cause abnormal behaviour, summing up to a very small force change in the grand scheme of things, and i will hope to still land in a reasonable metric of drag coefficient for the sphere. HOWEVER, if the simulation breaks or if the results are was outside the bounds of a reasonable drag coefficient, then i will look back into this error in much more depth and attempt to solve it. i think that i have reason to believe that the simulation should be fine for the most part, because the surface of the mesh itself does not have weird protrusions themselves, and the only the check actually highlighted problematic areas, while those highlighted areas are not actual features of the mesh itself, just locations of potential abnormal behaviour. at least that is what i think that is, i will continue on grinding though the config files, as this first test will be setting up finding the drag coefficient of the actual rocket itself, plus setting up all the force functions for each of the nozzle diameters, then i can finally write a simulation-backed hypothesis, but not before i make a hypothesis before that, where i have ran zero actual simulations other than this first calibration one with the sphere. i sure hope that this will be much faster than setting up the config files and all that other jazz, because all ill have to change is the speed and viscosity of the fluid, plug it into equations, and find out how the force and momentum of the pressurized air and water gets transferred into the bottle, and how external forces might change the maximum height and trajectory.



**2026-12-15 (Day 11)**

i have finally finished the config of the config files, so that the fluid solver can be run. i realized that most of the fluid solver settings have already been set up using the incompressiblefluid solver, and that all i needed to really change was the type of flow i wanted to simulate (i will run turbulent and laminar models), and whether to find a transient solution, or a steadystate solution. i also changed controldicts, as that is where the delta t and timestamp settings are, with start and end points. i will need to determine timestep independence through running it at multiple different dts, and figuring out the drag force, but all that jazz will come after getting the software to run without errors. i believe that all the other setting in controldict are related to the storage of the solved information, and how compressed you want the files to be. i will leave them unchanged because i dont want it to do weird and unintended stuff if i mess around without getting it working yet. my next imminent action the next day i work on this is to actually test the solver itself, and see if it does what i intend it to. i was going to use something like simplefoam or pimplefoam for the solutions, but i found that when i used the -help command on openfoam for these solvers, it basically said that they still existed, but has been superseded by the incompressible fluid solver, which i presume is a more generalized case solver than any of those two, and has them under its umbrella. thats pretty nice, and it makes my life easier.





**2026-12-16 (technically also 2026-12-17) (Day 12)**

i have finished configuration, and i have also found out how to run processors in parallel to speed it up. i learned that 16x the processors will take 3x less time, as my original time estimate was \~10 days of simulation time. now its \~3 days. my figure is ExecutionTime = 861.31065 s  ClockTime = 862 s  Time = 0.0688s. where time is simulated time elapsed, and execution time is actual real time passed. my cpu usage is at 50%, and my ram usage is elevated. my computer fans are high to keep cooling, and i expect my workroom to become a literal sauna. but, passive heating during the winter months, even though its literally lost energy from heat from processing. if i am to make this reproducible, ill need to heavily optimize this, and make sure the same lesson can be learnt with much less processing power. i can only do this however, by running this inefficient preliminary test, to gain valuable insights to how the software works. the log and simulation files are going to be ginormous, and ill have to definitely use lfs, as i expect this to be gigabytes. i hope i get a cool video out of this simulation at least. time to run this overnight and check the progress later.





**2026-12-29 (Day 13)**

i had a long hiatus from winter break, but now it is time to grind again.



the simulation has completed on the 19th in the afternoon, and there are 16 cores with each one of them storing each saved timestamp. i learned that i do not have enough disk space to reconstruct them, and reconstructing them would not make it smaller. i also realized too late that 16 processors might be slower than 8, as my cpu has 8p and 16e cores, where the 8 are much better, and adding more would just slow down the processing. next time, i will use 8 processors.



i have finally finished post-processing setup and media generation for the simulation. it is also worth noting that the simulation files are around 200GB, blowing up the entire project repository to about 1000x the data usage on lfs, which is what i will not be doing, as the simulation can be generated if you download the project files and run the commands i did, which will be detailed in a report after i commit the media. for one of the videos of the simulation, i used a slice at y=0, and used a colour scale on the depicted cells to show the magnitude of the velocity (U) in the x direction, and it showed basic wakes breaking off in an oscillating pattern. if i wanted something accurate, i would have had to increase the amount of cells in the blockmesh, as they were much lower than my snappyhexmesh, which is why the resolution near the sphere was so much higher than far from the sphere. for the other video, i used arrows as vectors, with the colour being the magnitude of the velocity, and direction being the direction of the velocity, and the scale of the arrows are related to the magnitude of its components. this is to highlight the wake, as the wake doesn't travel perfectly straight, and as the velocity is oblique, it is shown as it has thickness, while the regular airstream travels almost straight down the x-axis, being super thin and skinny, making the regular flow almost invisible, but still visually there. next time, i will need to find the drag force, or calculate it, then calculate the drag coefficient, and compare it to a cited metric for the drag coefficient of a sphere, then ill have to finish up my notes, then compile everything into a report. this is a validation and exploratory report as i create my workflow method and template for future simulations



**2027-01-01 and 2027-01-02 (Day 14)**

i have done a few small things this time. i changed the .dat files from regular git to lfs because i forgot to earlier. i also realized that i forgot to set the force coeffs config, so i do not have any meaningful force or moment data, but that is fine because the current test is an exploratory test for drag coefficient, which has recorded data within forceCoeffs.dat as the drag coefficient itself, so i do not need the net force to calculate the drag coefficient. next time however, i should make sure that it is set up properly so i do get force data, which will be used to figure out trajectories. i have also pivoted to using jupyter, wolfram engine, and python as a way to graph data from my .dat, and i will need to set up a small script within the wolfram kernel to graph the drag coefficient, extract the mean, minimum, maximum, and prune out any weird artifacts or anomalies, especially at the start of the simulation. i will have to learn a bit of the mechanics behind wolfram engine, but hopefully i can start the report after im done analyzing. also happy new year, its the big 27 now.

