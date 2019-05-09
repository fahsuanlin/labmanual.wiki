## 1. Create evoked fields
[[This script file](https://github.com/fahsuanlin/labmanual/blob/master/scripts/make_erf_041019.m)] calculates the evoked responses. It reads for ".con" files. The trigger lines were set to 193 and 194. The MEG channels are between rows 1 and 157.

## 2. Examine evoked fields
### Examine evoked fields on a 2D plot 
[[This script file](https://github.com/fahsuanlin/labmanual/blob/master/scripts/show_erf.m)] shows the evoked response (from "erf_041019.mat" with the first trigger) at all MEG channels over a 2D plane. It calls ```etc_plotEF_kit.m```. It needs one ".con" data file to get the label for each MEG channel.

You can click each sub-plot to enable a separate and enlarged plot of the selected channel.

[[https://github.com/fahsuanlin/labmanual/blob/master/images/sinica_meg_041019_erf_2D_annot.png]]

### Examine evoked fields on a head model 
[[This script file](https://github.com/fahsuanlin/labmanual/blob/master/scripts/show_erf_topo.m)] shows the evoked response (from "erf_041019.mat" with the first trigger) at all MEG channels over a head. It calls ```etc_render_topo.m```. It needs the file (```meg_fwd_prep_032819.mat```) for the description of head model, MEG channel names, and MEG channel location.

[[https://github.com/fahsuanlin/labmanual/blob/master/images/sinica_meg_041019_erf_topo_annot.png]]

## 3. Create boundary element models and source spaces
The inner-skull, outer-skull, and outer-skin surfaces are created by the watershed algorithm by MNE using FreeSurfer. However, they may be too dedicate for forward model computation. This means that the calculation will take a long time. To save time, here are commands to create surfaces of coarser resolution. We attempt to reduce the number of vertices in the surface triangulation to 10% of the original surface.

```
#perpare surfaces; decimate the resolution
mris_decimate -d 0.1 inner_skull.surf inner_skull_d10.surf
mris_decimate -d 0.1 outer_skull.surf outer_skull_d10.surf
mris_decimate -d 0.1 outer_skin.surf outer_skin_d10.surf
```
## 3. Generate the forward model.
This is done by the [OpenMEEG](https://openmeeg.github.io/) software. Use following commands to create a forward model.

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