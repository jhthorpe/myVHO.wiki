# Running myVHO
myVHO has been designed to integrate with the [CFOUR](http://cfour.de) quantum chemistry package. It can easily be extended to support others, if needed.

## Polynomial Potential
1. Perform a vibrational calculation in CFOUR. For quadratic terms, you only need a harmonic vibrational calculation. For up to quartic terms, an anharmonic calculation is necessary. Copy the following files from the anharmonic calculation into the working directory for myVHO: quadratic, cubic, quartic
2. Create the file 'voff.in'. This is the number of translational and rotational modes of the molecule. 
3. Create the file 'vho.in'. See the appropriate wiki page. Job type and basis type must both be set to 1.
4. Run vho with the command 'xvho'. 