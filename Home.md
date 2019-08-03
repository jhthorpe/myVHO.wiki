Welcome to the myVHO wiki!

This is a program that, given a grid of potential energies and a mass, will calculate the solutions to the time independent Schrödinger equation in a basis of harmonic oscillator wavefunctions. It can currently handle the following representations of the potential energy term in the Watson Hamiltonian:
1. Polynomial expansion up to quartic terms.
2. Gaussian integration of the diagonal terms, with polynomial off-diagonal up to quartic.
3. Gaussian integration of all terms.    

I have implemented NaN and Infty checks, however some fine tuning of the numerical integrals is sometimes required if you request too large of a basis set or too many abscissa in the case of Gaussian Quadrature. If this is the case, please contact the authors (or fiddle around in the code yourself, but don't hold me responsible for reckless changes).