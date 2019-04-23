## 1. Create evoked field

## 2. Create boundary element models and source spaces
Use MNE
```
#perpare surfaces; decimate the resolution
mris_decimate -d 0.1 inner_skull.surf inner_skull_d10.surf
mris_decimate -d 0.1 outer_skull.surf outer_skull_d10.surf
mris_decimate -d 0.1 outer_skin.surf outer_skin_d10.surf
```
Use following commands to create a forward model.

```
#OPENMEEG routines
om_assemble -HeadMat 041019_d10_bem.geom 041019_d10_bem.cond 041019_d10.hm 
om_assemble -DSM 041019_d10_bem.geom 041019_d10_bem.cond 041019_d10-lh.dip 041019_d10-lh.dsm brain 
om_assemble -DSM 041019_d10_bem.geom 041019_d10_bem.cond 041019_d10-rh.dip 041019_d10-rh.dsm brain 
om_assemble -h2mm 041019_d10_bem.geom 041019_d10_bem.cond 041019_d10.squids 041019_d10.h2mm
om_assemble -ds2mm 041019_d10-lh.dip 041019_d10.squids 041019_d10-lh.ds2mm 
om_assemble -ds2mm 041019_d10-rh.dip 041019_d10.squids 041019_d10-rh.ds2mm
om_minverser 041019_d10.hm 041019_d10.hm_inv
om_gain -MEG 041019_d10.hm_inv 041019_d10-lh.dsm 041019_d10.h2mm 041019_d10-lh.ds2mm 041019_d10-lh.gain
om_gain -MEG 041019_d10.hm_inv 041019_d10-rh.dsm 041019_d10.h2mm 041019_d10-rh.ds2mm 041019_d10-rh.gain

```

## 3. Make forward model files by creating soft links
While OpenMEEG generates forward model files in Matlab format, Matlab cannot read those files directly, presumably due to file name setting. We address this issue by creating soft links.
```
!ln -s 041019_d10-lh.gain lh_gain.mat
!ln -s 041019_d10-rh.gain rh_gain.mat
```