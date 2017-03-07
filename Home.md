# Introduction
The use of acoustic modelling has expanded from theatre and concert hall
design using scale models, through to large format loudspeaker system
deployment, environmental noise studies, virtual reality applications, and
video game auralization using innovative tools[1][2]. Many of the packages
used to simulate acoustic behaviour, do so using estimation and simplified
physical concepts that do not directly simulate wave behaviour or produce
direct solutions.

Time domain methods for solving a simplified wave equation for acoustics
may produce direct auralization of sound fields including fundamental acoustic
phenomena, as well as providing a visual intuition for acoustic behaviour.
These methods are still far from suitable for real-time simulation across the
full frequency spectrum, but improvements in method application and
parallelisation of processes continues to bring real time acoustic simulation
closer to reality[3].

Applying these methods to very large acoustic problems such as arenas, stadia
& cathedrals is not trivial, due to in part to the increased scale of computations
to undertake. The aim of this dissertation is to explore two methods of solving
the acoustic wave equation in a time-stepping fashion, that may significantly
reduce total computation time for very large problems. These methods are the
Sparse Finite Difference Time Domain Method(SFDTD), and the
Pseudospectral Time Domain Method(PSTD). In this proposal, the second
order Finite Difference Time Domain Method(FDTD) is introduced, as this is
the benchmark method for the dissertation. The two methods of interested are
introduced. Finally, some concepts around parallelisation are discussed.

