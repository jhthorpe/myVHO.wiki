# Structure of the vho.in input file
The vho.in file contains all the input options. Things must be put in the exact order specified below, though at some point I might make the input parser more flexible.    

Line 1 : [job type]    
Line 2 : [basis type]     
Line 3 : [number of dimensions/vibrational modes]     
Line 4 : [number of basis for mode 1]  [number of basis for mode 2] ...    
Line 5 : [number of eigenvalues]     
Line 6 : [Available memory in MB]    

The options available are as follows:
### Job Type    
 1    : Polynomial potential        
-2    : Generate points for gaussian quadrature of diagonal terms    
 2    : Use pre-calculated points for gaussian quadrature of diagonal terms     
-3    : Generate points for full dimensional gaussian quadrature    
 3    : Use pre-calculated points for full dimensional gaussian quadrature       

### Basis Type
1     : Harmonic Oscillator basis functions