My modifications: 


In domain.F90 I commented this 2 lines that were giving problems: 

`      IF( ln_sco .OR. ln_mes ) THEN             ! s-coordinate: store grid stiffness ratio  (Not required anyway)`
         `CALL dom_stiff( z2d )`
         `CALL iom_rstput( 0, 0, inum, 'stiffness', z2d )        ! Max. grid stiffness ratio`
`!         CALL dom_stiff_3D( z3d )`
         `CALL iom_rstput( 0, 0, inum, 'stiff3D', z3d )          ! 3D stiffness ratio`
`!         CALL saw_tooth( z2d )`
         `CALL iom_rstput( 0, 0, inum, 'saw_tooth', z2d )        ! Saw_tooth diagnostic`
      `ENDIF`

I was not managing to compile with your domzgr.F90, so what I did is adding in mine the rimwidth modification bit...


`! CEOD`
`--`
  `| ! Add on some reference level to make nagative bathy positive to create`
  `| ! sensible e3t_0's`
  `| !CEOD MAKE points on the perimeter assuming a bondary is here on shallower than`
  `| !10m so that tide can be specified here.`
  `| if(1==1) then !CEOD BDY CASE`
  `| DO jj = 1, jpj`
  `| DO ji = 1, jpi`
  `| !CEODIF( mig(ji) <= 2 .or. mjg(jj) <= 2  .or. mig(ji) >= jpiglo-2 .or.  mjg(jj) >=jpjglo-2) then`
  `| IF( mig(ji) <= 15   .or. mjg(jj) <=15  .or.  mjg(jj) >=jpjglo-15) then`
  `| IF( bathy(ji,jj) > 0.0)   then`
  `| bathy(ji,jj) = max(10.0,bathy(ji,jj)) !`
  `| ENDIF`
  `| ENDIF`
  `| END DO`
  `| END DO`
  `| endif !CEOD END BDY CAE`
  `| bathy(:,:) = bathy(:,:) + rn_wd_ref_depth !  Arbitrary reference level, This needs`
  `| !  to be accounted for in istate in the actual model and bdys etc.`
  `| !CEODTEMP      where (bathy (:,:) .lt. 0.5)  bathy(:,:) = 0.0 !added clearance for min depth values  0.5 never going to need more that 50cm`
  `| where (bathy (:,:) .lt. 0.5)  bathy(:,:) = 0.0 !added clearance for min depth values  0.5 never going to need more that 50cm`
  `| !CEOD FOR EXPLICIT10M      where (bathy (:,:) .lt. 0.0)  bathy(:,:) = 0.0 !added clearance for min depth values  0.5 never going to need more that 50cm`
  `| !First step excludes crazy points`
  `| !      where (bathy (:,:) .lt.  20.0 .and. bathy(:,:) >0.0)   bathy(:,:) = 20.0 !added clearance for min depth values  0.5 never going to need more that 50cm`
  `| !2nd step set to 10 any points btwee 0,-10`



`! CEOD`
`--`
  `| ! Add on some reference level to make nagative bathy positive to create`
  `| ! sensible e3t_0's`
  `| !CEOD MAKE points on the perimeter assuming a bondary is here on shallower than`
  `| !10m so that tide can be specified here.`
  `| if(1==1) then !CEOD BDY CASE`
  `| DO jj = 1, jpj`
  `| DO ji = 1, jpi`
  `| !CEODIF( mig(ji) <= 2 .or. mjg(jj) <= 2  .or. mig(ji) >= jpiglo-2 .or.  mjg(jj) >=jpjglo-2) then`
  `| IF( mig(ji) <= 15   .or. mjg(jj) <=15  .or.  mjg(jj) >=jpjglo-15) then`
  `| IF( bathy(ji,jj) > 0.0)   then`
  `| bathy(ji,jj) = max(10.0,bathy(ji,jj)) !`
  `| ENDIF`
  `| ENDIF`
  `| END DO`
  `| END DO`
  `| endif !CEOD END BDY CAE`
  `| bathy(:,:) = bathy(:,:) + rn_wd_ref_depth !  Arbitrary reference level, This needs`
  `| !  to be accounted for in istate in the actual model and bdys etc.`
  `| !CEODTEMP      where (bathy (:,:) .lt. 0.5)  bathy(:,:) = 0.0 !added clearance for min depth values  0.5 never going to need more that 50cm`
  `| where (bathy (:,:) .lt. 0.5)  bathy(:,:) = 0.0 !added clearance for min depth values  0.5 never going to need more that 50cm`
  `| !CEOD FOR EXPLICIT10M      where (bathy (:,:) .lt. 0.0)  bathy(:,:) = 0.0 !added clearance for min depth values  0.5 never going to need more that 50cm`
  `| !First step excludes crazy points`
  `| !      where (bathy (:,:) .lt.  20.0 .and. bathy(:,:) >0.0)   bathy(:,:) = 20.0 !added clearance for min depth values  0.5 never going to need more that 50cm`
  `| !2nd step set to 10 any points btwee 0,-10`

