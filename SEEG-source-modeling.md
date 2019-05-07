## Use OpenMEEG to calculate the forward operator
## 1. get evoked responses

[[script file](https://github.com/fahsuanlin/labmanual/blob/master/scripts/calculate_seeg_erp_050719.m)]

```
#OPENMEEG routines
om_assemble -HeadMat s036_d10_bem.geom s036_d10_bem.cond s036_d10.hm 

om_assemble -DSM s036_d10_bem.geom s036_d10_bem.cond s036_d10-lh.dip s036_d10-lh.dsm brain (565.551 s.)
om_assemble -DSM s036_d10_bem.geom s036_d10_bem.cond s036_d10-rh.dip s036_d10-rh.dsm brain (592.472 s.)

om_assemble -h2ipm s036_d10_bem.geom s036_d10_bem.cond s036_d10.seeg  s036_d10.h2ipm
om_assemble -ds2ipm s036_d10_bem.geom s036_d10_bem.cond s036_d10-lh.dip s036_d10.seeg seeg-lh.ds2ipm
om_assemble -ds2ipm s036_d10_bem.geom s036_d10_bem.cond s036_d10-rh.dip s036_d10.seeg seeg-rh.ds2ipm

om_minverser s036_d10.hm s036_d10.hm_inv

om_gain -InternalPotential s036_d10.hm_inv s036_d10-lh.dsm s036_d10.h2ipm seeg-lh.ds2ipm s036_d10-lh.gain.mat
om_gain -InternalPotential s036_d10.hm_inv s036_d10-rh.dsm s036_d10.h2ipm seeg-rh.ds2ipm s036_d10-rh.gain.mat
```

