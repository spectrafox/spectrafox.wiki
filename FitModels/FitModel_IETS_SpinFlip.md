#  Inelastic Tunneling Spectroscopy (IETS) - magnetic spin-flips

This fit model calculates the current by convolution of tip and sample density of states.

For the transition matrix element in the tunnel integral it uses the crystal field Hamiltonian:

[[images/IETS_SpinFlip_Hzfs.gif]]

Parameters:
- *D*: uniaxial anisotropy
- *E*: in-plane anisotropy
- *S*: spin operator

Additionally it adds the Zeeman contribution for an external magnetic field, and than diagonalizes the Hamiltonian
for a system with a given spin state.

to be continued