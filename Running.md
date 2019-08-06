# Running myVHO
myVHO has been designed to integrate with the [CFOUR](http://cfour.de) quantum chemistry package. It can easily be extended to support others, if needed.

## Polynomial Potential
1. Perform a vibrational calculation in CFOUR. For quadratic terms, you only need a harmonic vibrational calculation. For up to quartic terms, an anharmonic calculation is necessary. Copy the following files from the anharmonic calculation into the working directory for myVHO: 
* quadratic
* cubic
* quartic
* rota
* coriolis (not currently coded)
2. Create the file 'voff.in'. This is the number of translational and rotational modes of the molecule. 
3. Create the file 'vho.in'. See the appropriate wiki page. Job type and basis type must both be set to 1.
4. Run vho with the command 'xvho'. 

## Diagonal Potential with Gaussian Quadrature
1. Not really recommended, will write this up later.

## Fully Dimensional Potential with Gaussian Quadrature
1. Perform a vibrational calculation in CFOUR. For just potential and kinetic terms of the Watson Hamiltonian, only a harmonic calculation is required. Copy the QUADRATURE file to the myVHO working directory. If a second order treatment of the rotational terms is desired, copy the coriolis and rota files to the working directory as well. 
2. Generate the points and input files needed by setting the job type to -3 and the number of basis functions to the number of abscissa. 
3. Calculate the potential at the points specified in the points.txt file. Save these as V.in in the myVHO working directory. 
4. Change the vho.in file to have job type 3, and the number of basis functions to be the number of harmonic oscillator basis functions desired. 
5. Run vho with the command xvho.  