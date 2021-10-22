We made the open ocean boundary conditions using the PyNEMO tool. This includes time varying fields (SSH and barotropic currents) and tidal harmonics (which NEMO reconstructs on-the-fly). An overview of PyNEMO usage.

Even for a simulation is frozen boundaries, you need a coordinates.bdy.nc file (generated here) to tell NEMO where the frozen boundaries are..

Workflow:

### 1) Install PyNEMO on ARCHER 2: 
instructions 
[here](https://github.com/JMMP-Group/SEVERN-SWOT/wiki/Notes-setting-up-PyNEMO-on-ARCHER2#notes-setting-up-pynemo-on-archer2)

### 2) Prepare data inputs
Transfer all files you need (they are on /projectsa in this case we are transferring them from livljobs*)### 2) Prepare data inputs

pippo


```
  cd /work/$USER/SEVERN-SWOT/BUILD_CFG/DOMAIN
```

Need to create a mask file. The mask variable takes values (-1 mask, 1 wet/active domain, 0 land). Need to
only mask a single point around the edge since the rimwidth is considered to be
part of the active domain.

PyNEMO looks for the interface between -1 and 1 to generate boundary forcings. Get a
template from domain_cfg.nc and then modify as desired around the boundary.

Maked the entire boundary "land=0", except for the wet bits along the southern boundary
which are "mask=-1"::

```
  cd /work/$USER/SEVERN-SWOT/BUILD_CFG/DOMAIN/
  module load nco/gcc/4.4.2.ncwa
  rm -f bdy_mask.nc tmp[12].nc
  ncks -v top_level domain_cfg.nc tmp1.nc
  ncrename -h -v top_level,mask tmp1.nc tmp2.nc
  ncwa -a t tmp2.nc bdy_mask.nc
  rm -f tmp[12].nc
```
Then in python edit the westward boundary value only::
``
python
``
Then
```
import netCDF4
import numpy as np
dset = netCDF4.Dataset('bdy_mask.nc','a')
[ny,nx] = np.shape(dset.variables['mask'][:])
for i in range(ny):
  if dset.variables['mask'][i,1] == 1:
    dset.variables['mask'][i,0] = -1
  else:
    dset.variables['mask'][i,0] = 0

dset.variables['mask'][248::,0:20] = 0 # Mask out rogue 'lake'.
dset.close()
exit()
```