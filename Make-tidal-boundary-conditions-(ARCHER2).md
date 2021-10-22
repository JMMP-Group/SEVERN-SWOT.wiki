We made the open ocean boundary conditions using the PyNEMO tool. This includes time varying fields (SSH and barotropic currents) and tidal harmonics (which NEMO reconstructs on-the-fly). An overview of PyNEMO usage.

Even for a simulation is frozen boundaries, you need a coordinates.bdy.nc file (generated here) to tell NEMO where the frozen boundaries are..

Workflow:

1) Install PyNEMO
