Welcome to the myVHO wiki!

This is a program containing various methods of diagonalizing the Watson Hamiltonian in the Harmonic Oscillator basis, with J=0. It currently provides to means to express the potential energy term in the following ways:  
   
1. Polynomial expansion up to quartic terms.
2. Gaussian integration of the diagonal terms, with polynomial off-diagonal up to quartic.
3. Gaussian integration of all terms.      

Additionally, contributions from the Coriolis and Pseudopotential terms are included up to second order (though work is ongoing to include them up to fourth). Currently, only energies can be determined, though later intensities and other useful quantities will be implemented.       

I have implemented NaN and Infty checks, however some fine tuning of the numerical integrals is sometimes required if you request too large of a basis set or too many abscissa in the case of Gaussian Quadrature. If this is the case, please contact the authors (or fiddle around in the code yourself, but don't hold me responsible for reckless changes).