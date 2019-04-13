# Running myVHO

You will need two things:
1. the input file: 'vho.dat'
2. the surface file: 'Vq'

Here is an example input file
line1: nbasis 50   #int  :  number of basis functions
line2: vmax   4    #int  :  number of solutions to print 
line3: Q_eq   0.5  #real :  equilibrium position (this will be r0 of the harmonic oscillator basis functions)
line4: mass   2.0  #real :  reduced mass of the oscillator 
line5: units  1    #int  :  unit options, see below
line6: fit    3    #int  :  fitting options