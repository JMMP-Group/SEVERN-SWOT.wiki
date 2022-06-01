### Recreate bathy file with -9999.99 to land: 
In $DOMAIN
`ncap2 -s 'where(Bathymetry == 0) Bathymetry=-9999.99' bathy_meter.nc tmp1.nc`
`mv tmp1.nc bathy_meter.nc`


This step requires some pre-processing of a bathymetry file, downloaded from GEBCO. The region downloaded should
be copied to 'DOWNLOADS' for pre processing. E.g.
```
scp gebco_2020_n51.8_s50.1_w-6.9_e-2.0.nc $USER@login.archer2.ac.uk:/work/n01/n01/$USER/SEVERN-SWOT/DOWNLOADS/.
```

Process the bathymetry in DOWNLOADS: modify the 'elevation' variable such that water depths are positive and **land points are -9999.99**.
```
module load nco/5.0.5
module load libfabric/1.11.0.4.71
export BATHYFILE=gebco_2020_n51.8_s50.1_w-6.9_e-2.0.nc
ncap2 -s 'where(elevation > 0) elevation=9999.99' $BATHYFILE tmp.nc
ncflint --fix_rec_crd -w -1.0,0.0 tmp.nc tmp.nc gebco_in.nc
```

Then block out areas of water that you don't want to simulate in python.
1st Make a copy for editing:

``cp gebco_in.nc fixed_bathy.nc``

2nd load python modules:

```
module load cray-python
module load netcdf4/1.5.7
```

3rd execute in python:
```
python
import netCDF4  
import numpy as np
dset = netCDF4.Dataset('gebco_in.nc','r')
dout = netCDF4.Dataset('fixed_bathy.nc','a')

dout.variables['elevation'][0:99,:] = -9999.99
dout.variables['elevation'][0:200,650::] = -9999.99

dset.close()
dout.close()
exit()
```

If happy relabel and copy to `BUILD_CFG/DOMAIN` location (as required in script: `make_bathymetry_from_gebco.sh`):

``
cp fixed_bathy.nc $WDIR/BUILD_CFG/DOMAIN/gebco_in.nc
``

Then in SCRIPTS run:

``` . ./make_bathymetry_from_gebco.sh```

_Things I'm trying_
_in $DOMAIN_
```
module load nco/5.0.5
ncap2 -s 'Bathymetry(0,0)=-9999.99' bathy_meter.nc bathy_meter.nc -O
ncap2 -s 'Bathymetry(105:116,108:117)=-9999.99' bathy_meter.nc bathy_meter.nc -O
ncap2 -s 'Bathymetry(225:255,321:341)=-9999.99' bathy_meter.nc bathy_meter.nc -O
ncap2 -s 'Bathymetry(249:263,0:20)=-9999.99' bathy_meter.nc bathy_meter.nc -O
ncap2 -s 'Bathymetry(105:115,105:115)=-9999.99' bathy_meter.nc bathy_meter.nc -O
```
_from Jason's code_
```
mv usrdef_istate.F90 MY_SRC/usrdef_istate.F90_constTS
```
### Re-compile modified NEMO tools: 
From the repository ([https://github.com/JMMP-Group/CO_AMM15](https://github.com/JMMP-Group/CO_AMM15)) I have copied the folder BUILD_CFG/domwad in with the modified .f90 tools routine. It is saved in my $DOMAIN folder (NOTE: I have modified the routines because initially they were not compiling, my changes are listed at the bottom of this page). 
I have modified the make_tools.sh to add a copy of the modified routines before compiling the tools, check that the copy is uncommented and then in SCRIPTS run: 
`. ./make_tools.sh `

Then move into $DOMAIN, I have modified the namelist_cfg to include the changes specified here: [https://github.com/endaodea/DOMAINCFG_BASED_ON_36_NEMO/wiki](https://github.com/endaodea/DOMAINCFG_BASED_ON_36_NEMO/wiki), check the changes are there, then in SCRIPTS run:

`. ./make_domain_cfg.sh`

Two new variables are added: rn_wd_ref_depth and ht_wd. The former is set in the namelist file in $DOMAIN.

### My modifications to the code


In domain.F90 I commented this 2 lines that were giving problems: 



```   
IF( ln_sco .OR. ln_mes ) THEN             ! s-coordinate: store grid stiffness ratio  (Not required anyway)
         CALL dom_stiff( z2d )`
         CALL iom_rstput( 0, 0, inum, 'stiffness', z2d )        ! Max. grid stiffness ratio
!         CALL dom_stiff_3D( z3d )
         CALL iom_rstput( 0, 0, inum, 'stiff3D', z3d )          ! 3D stiffness ratio
!         CALL saw_tooth( z2d )
         CALL iom_rstput( 0, 0, inum, 'saw_tooth', z2d )        ! Saw_tooth diagnostic
ENDIF
```

I was not managing to compile with the given domzgr.F90, so what I did is adding in mine the rimwidth modification bit...

```
! CEOD
! Add on some reference level to make nagative bathy positive to create
! sensible e3t_0's
!CEOD MAKE points on the perimeter assuming a bondary is here on shallower than
!10m so that tide can be specified here.
       if(1==1) then !CEOD BDY CASE
      DO jj = 1, jpj
         DO ji = 1, jpi
             !CEODIF( mig(ji) <= 2 .or. mjg(jj) <= 2  .or. mig(ji) >= jpiglo-2 .or.  mjg(jj) >=jpjglo-2) then
             IF( mig(ji) <= 9   .or. mjg(jj) <= 9 .or.  mjg(jj) >=jpjglo-9) then
                IF( bathy(ji,jj) > 0.0)   then
                   bathy(ji,jj) = max(10.0,bathy(ji,jj)) !
                ENDIF
            ENDIF
          END DO
       END DO
        endif !CEOD END BDY CAE
       bathy(:,:) = bathy(:,:) + rn_wd_ref_depth !  Arbitrary reference level, This needs
                                     !  to be accounted for in istate in the actual model and bdys etc.
      !CEODTEMP      where (bathy (:,:) .lt. 0.5)  bathy(:,:) = 0.0 !added clearance for min depth values  0.5 never going to need more that 50cm
      where (bathy (:,:) .lt. 0.5)  bathy(:,:) = 0.0 !added clearance for min depth values  0.5 never going to need more that 50cm
      !CEOD FOR EXPLICIT10M      where (bathy (:,:) .lt. 0.0)  bathy(:,:) = 0.0 !added clearance for min depth values  0.5 never going to need more that 50cm
       !First step excludes crazy points
       !      where (bathy (:,:) .lt.  20.0 .and. bathy(:,:) >0.0)   bathy(:,:) = 20.0 !added clearance for min depth values  0.5 never going to need more that 50cm
      !2nd step set to 10 any points btwee 0,-10
```

