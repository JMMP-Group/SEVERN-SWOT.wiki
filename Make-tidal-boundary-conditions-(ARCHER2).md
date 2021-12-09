We made the open ocean boundary conditions using the PyNEMO tool. This includes time varying fields (SSH and barotropic currents) and tidal harmonics (which NEMO reconstructs on-the-fly). An overview of PyNEMO usage.

Even for a simulation is frozen boundaries, you need a coordinates.bdy.nc file (generated here) to tell NEMO where the frozen boundaries are..

Workflow:

### 1) Install PyNEMO on ARCHER 2: 
instructions 
[here](https://github.com/JMMP-Group/SEVERN-SWOT/wiki/Notes-setting-up-PyNEMO-on-ARCHER2#notes-setting-up-pynemo-on-archer2)

### 2) Prepare data inputs
Transfer all files needed (parent tides files, parent coordinates and mask files)
We have them /projectsa in this case and we are transferring them from livljobs*)

```
scp /projectsa/NEMO/Forcing/FES2014/ocean_tide_extrapolated/m2.nc $USER@login.archer2.ac.uk:/work/n01/n01/$USER/SEVERN-SWOT/BUILD_CFG/OPEN_BOUNDARIES/FES2014/M2_Z.nc
scp /projectsa/NEMO/Forcing/FES2014/northward_velocity/m2.nc $USER@login.archer2.ac.uk:/work/n01/n01/$USER/SEVERN-SWOT/BUILD_CFG/OPEN_BOUNDARIES/FES2014/M2_V.nc
scp /projectsa/NEMO/Forcing/FES2014/eastward_velocity/m2.nc $USER@login.archer2.ac.uk:/work/n01/n01/$USER/SEVERN-SWOT/BUILD_CFG/OPEN_BOUNDARIES/FES2014/M2_U.nc
scp /projectsa/NEMO/Forcing/FES2014/ocean_tide_extrapolated/s2.nc $USER@login.archer2.ac.uk:/work/n01/n01/$USER/SEVERN-SWOT/BUILD_CFG/OPEN_BOUNDARIES/FES2014/S2_Z.nc
scp /projectsa/NEMO/Forcing/FES2014/northward_velocity/s2.nc $USER@login.archer2.ac.uk:/work/n01/n01/$USER/SEVERN-SWOT/BUILD_CFG/OPEN_BOUNDARIES/FES2014/S2_V.nc
scp /projectsa/NEMO/Forcing/FES2014/eastward_velocity/s2.nc $USER@login.archer2.ac.uk:/work/n01/n01/$USER/SEVERN-SWOT/BUILD_CFG/OPEN_BOUNDARIES/FES2014/S2_U.nc
scp /scratch/thopri/FES/grid_fes.nc $USER@login.archer2.ac.uk:/work/n01/n01/$USER/SEVERN-SWOT/BUILD_CFG/OPEN_BOUNDARIES/FES2014/grid_fes.nc

scp /projectsa/accord/SANH_jenjar/CMEMS_SANH/CMEMS_subdomain_coordinates.nc $USER@login.archer2.ac.uk:/work/n01/n01/$USER/SEVERN-SWOT/BUILD_CFG/OPEN_BOUNDARIES/
scp /projectsa/accord/SANH_jenjar/CMEMS_SANH/TEST_pynemo3/inputs_src_zgr.ncml $USER@login.archer2.ac.uk:/work/n01/n01/$USER/SEVERN-SWOT/BUILD_CFG/OPEN_BOUNDARIES/

scp /projectsa/NEMO/nibrun/ARCHER_DATA/INPUTS/AMM15/amm15_mask_forSBCinterpolation.nc $USER@login.archer2.ac.uk:/work/n01/n01/$USER/SEVERN-SWOT/DOWNLOADS

scp -r /projectsa/accord/SANH_jenjar/CMEMS_SANH/CMEMS_data/2005/ $USER@login.archer2.ac.uk:/work/n01/n01/$USER/SEVERN-SWOT/DOWNLOADS
scp -r /projectsa/accord/SANH_jenjar/CMEMS_SANH/UV_components/2005/ $USER@login.archer2.ac.uk:/work/n01/n01/$USER/SEVERN-SWOT/DOWNLOADS/UV_components
```



Need to create a mask file. The mask variable takes values (-1 mask, 1 wet/active domain, 0 land). Need to
only mask a single point around the edge since the rimwidth is considered to be
part of the active domain.

PyNEMO looks for the interface between -1 and 1 to generate boundary forcings. Get a
template from domain_cfg.nc and then modify as desired around the boundary.

Maked the entire boundary "land=0", except for the wet bits along the southern boundary
which are "mask=-1"::

```
  cd /work/n01/n01/$USER/SEVERN-SWOT/BUILD_CFG/DOMAIN/
  module load nco
  rm -f bdy_mask.nc tmp[12].nc
  ncks -v top_level domain_cfg.nc tmp1.nc #it might be domain_cfg_$REPO.nc
  ncrename -h -v top_level,mask tmp1.nc tmp2.nc
  ncwa -a t tmp2.nc bdy_mask.nc
  rm -f tmp[12].nc
```
Then in python edit the westward boundary value only #micdom temporary note: netCDF4 not available use PyNEMO environment (conda activate pynemo3)::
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


### 3) Prepare PyNEMO files

The ``namelist*.bdy`` drives PyNEMO and
has input files which point to the data sources `sn_src_hgr`, `sn_src_zgr`, `sn_src_msk`. These source files are the parent files for the (non-harmonic) time varying boundaries. Even if only tides are being generated these need to be specified and real because their presence is checked before running the tide bit of code.

The ``ncml`` files remap some variable names in the source and destination files.

``
cd /work/n01/n01/$USER/SEVERN-SWOT/BUILD_CFG/OPEN_BOUNDARIES/
``

Copy the NCML files that control the output:
```
cp -r /work/n01/n01/$USER/PyNEMO/pynemo/output_NCML .
```


Modify ```namelist_FES2014.bdy``` so that it points to the correct files: 

```
!------------------------------------------------------------------------------
!  grid information
!------------------------------------------------------------------------------
  sn_src_hgr = '/work/n01/n01/micdom/SEVERN-SWOT/DOWNLOADS/coordinates_AMM15.nc'   !  parent /grid/
   sn_src_zgr = 'inputs_src_zgr.ncml'   !  parent
   sn_dst_hgr = '../DOMAIN/domain_cfg.nc'  ! child #it might be domain_cfg_$REPO.nc
   sn_dst_zgr = 'inputs_dst.ncml' ! rename output variables
   sn_src_msk = '/work/n01/n01/micdom/SEVERN-SWOT/DOWNLOADS/amm15_mask_forSBCinterpolation.nc'       ! parent
   !sn_bathy   = 'inputs_dst_bath.ncml'        ! child
   sn_bathy   = '../DOMAIN/bathy_meter.nc'        ! child
```

Change also ```sn_src_dir``` year in ```namelist_FES14.bdy``` so that it is consistent with ```nn_year_000``` and ```nn_year_end```   
  
```sn_src_dir = './NCML/CMEMS_2005.ncml' ```

_NOTE Open the ncml file and change the paths . The year should be consistent with the dates of the run. 

```
  <aggregation type="joinExisting" dimName="time" >
                <scan location="/work/n01/n01/micdom/SEVERN-SWOT/DOWNLOADS/CMEMS_DATA/2005/"  regExp=".*download.nc$" />
        </aggregation>
     </netcdf>
     <netcdf xmlns="http://www.unidata.ucar.edu/namespaces/netcdf/ncml-2.2">
        <aggregation type="joinExisting" dimName="time" >
           <scan location="/work/n01/n01/micdom/SEVERN-SWOT/DOWNLOADS/UV_components/2005/"  regExp=".*download_UV.nc$" />
        </aggregation>
```


### 4) Run PyNEMO

```
conda activate pynemo3:
mkdir OUTPUT
pynemo -s namelist_FES14.bdy
```

This creates files in `OUTPUT`:
```
coordinates.bdy.nc
SEVERN_FES14_bdytide_M2_grd_U.nc
SEVERN_FES14_bdytide_M2_grd_V.nc
SEVERN_FES14_bdytide_M2_grd_Z.nc
SEVERN_FES14_bdytide_S2_grd_U.nc
SEVERN_FES14_bdytide_S2_grd_V.nc
SEVERN_FES14_bdytide_S2_grd_Z.nc
```

if the number of constituents to be created is more than two, is advisable to run PyNEMO as a job, using a slurm script like this:

``#!/bin/bash``
``#SBATCH --job-name=pynemo``
``#SBATCH --time=00:10:00``
``#SBATCH --nodes=1``
``#SBATCH --ntasks=3``
``#SBATCH --account=n01-ACCORD``
``#SBATCH --partition=serial``
``#SBATCH --qos=serial``

# Setup the job environment (this module needs to be loaded before any other modules)
source ~/.bashrc
conda activate pynemo3
cd /work/n01/n01/$USER/SEVERN-SWOT/BUILD_CFG/OPEN_BOUNDARIES/
pynemo -s namelist_FES14.bdy
~                                  


### 5) Make sure any output is where it is supposed to end up

Rename and move files (names are not quite what will be expected `*grid_[UVT].nc`)
```
mv SEVERN_FES14_bdytide_M2_grd_U.nc SEVERN_FES14_bdytide_M2_grid_U.nc
mv SEVERN_FES14_bdytide_S2_grd_U.nc SEVERN_FES14_bdytide_S2_grid_U.nc
mv SEVERN_FES14_bdytide_M2_grd_V.nc SEVERN_FES14_bdytide_M2_grid_V.nc
mv SEVERN_FES14_bdytide_S2_grd_V.nc SEVERN_FES14_bdytide_S2_grid_V.nc
mv SEVERN_FES14_bdytide_M2_grd_Z.nc SEVERN_FES14_bdytide_M2_grid_T.nc
mv SEVERN_FES14_bdytide_S2_grd_Z.nc SEVERN_FES14_bdytide_S2_grid_T.nc

cp OUTPUT/SEVERN_FES14_bdy* /work/n01/n01/$USER/SEVERN-SWOT/INPUTS/TIDES/.
cp OUTPUT/coordinates.bdy.nc /work/n01/n01/$USER/SEVERN-SWOT/INPUTS/OBC/.
```

