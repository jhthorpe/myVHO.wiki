If a more general treatment is required (do not get your hopes up about this ever being implemented, mind you), it can be very helpful to use an established Quantum Chemistry package to generate the grids myVHO needs. In this case, I recommend CFOUR, which has an inbuilt rectilinear normal coordinate grid calculation scheme. To use this output, do the following:

1) Run a harmonic vibrational calculation in cfour. Save the QUADRATURE file. 
2) Use the undisplaced coordinates and the displacement coordinates of choice in a %grid calculation, with a decent number of grid points (myVHO's integrals are not very sophisticated, and need more points than more developed programs). 
3) Process the output of the grid points from CFOUR, and save them in the 'Vq' file the following manner:  
[point number] [displacement coordinate scalar] [energy in hartrees]
4) run myVHO with "units 0", "qeq 0.0", and the "mass xxx", where xxx is the square root of the reduced mass along the normal mode _in atomic units_. I will eventually implement a more intelligent way of doing this, but not for now.
5) run myVHO  