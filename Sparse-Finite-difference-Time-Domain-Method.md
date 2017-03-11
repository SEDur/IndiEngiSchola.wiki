# The Sparse Finite Difference Time Domain Method

The sparse finite difference time domain method or SFDTD, is a variation on the FDTD method that may reduce computation time in high order FDTD schemes.

A sparse matrix in mathematics is defined as a matrix where a significant portion of the cells contain no data or data that can be ignored.

When implementing high order finite difference time domain methods with very large domains, it may be important to recognise that solving the whole domain will take a significant amount of time. It may be possible to reduce computation time while maintaining the accuracy of a high order solution, by creating a window around regions where the pressure in the domain is apropriately high.

To create this window, we first normalise the domain by dividing it by a threshold. We then decimate and then enterpolate and finally round the domain the create a mask. whne solving the time step, 
