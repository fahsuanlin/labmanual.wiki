## Use OpenMEEG to calculate the forward operator
## 1. Calculate evoked responses

[[This script file](https://github.com/fahsuanlin/labmanual/blob/master/scripts/calculate_seeg_erp_050719.m)] calculates the evoked responses. It reads two auxiliary files:[["../epochs/seeg_channels.txt"](https://github.com/fahsuanlin/labmanual/blob/master/scripts/seeg_channels.txt)]  for channel names and [["../epochs/seeg_epoch_timepoints.txt"](https://github.com/fahsuanlin/labmanual/blob/master/scripts/seeg_epoch_timepoints.txt)] for time points. 

Two variables, 'erp_all' and 'C', are saved in the output file "erf_050719.mat". 

erp_all is an object cell, each one of which contains the evoked response of one condition. It has the following fields:
- erf: _c_ x _t_ matrix with _c_ contacts and _t_ time points
- name: a string cell of _c_ contact names
- trig_str: a string of condition
- timeVec: a vector of length _t_ describing the time stamps

## 2. Prepare files for forward solution calculation 
[[This script file](https://github.com/fahsuanlin/labmanual/blob/master/scripts/make_bem_d10_050619.m)] prepares files needed for forward calculation using OpenMEEG. It uses the files from FreeSurfer/MNE to generate source space description and geometries for inner skull, outer skull, and outer skin. Three files are needed to get the locations of electrode contacts in **pre-surgery MRI**.
- file_seeg_contact_postMR: the Matlab data file describing location of electrodes in the **post-surgery MRI** (e.g., electrode_040119_085342.mat).
- file_xfm: a registration file to transform **post-surgery T1 ** to **pre-surgery T1** (e.g., /Users/fhlin_admin/workspace/seeg/subjects/s031_post/tmp/register.dat').
- file_MRI_post: the "orig.mgz" file for **post-surgery** MRI (e.g., /Users/fhlin_admin/workspace/seeg/subjects/s031_post/mri/orig.mgz).

An image showing inner skull, outer skull, and outer skill geometries, as well as source points (in red) and SEEG electrode contacts (in blue) will be shown.

[[https://github.com/fahsuanlin/labmanual/blob/master/images/seeg_bem_050719.png]]

Generated files are:
- s031_d10-{lh, rh}.dip: the dipole current source (3 orthogonal directions at each location)
- s031_d10.seeg: locations of SEEG contacts
- scalp.tri, skull.tri, cortex.tri: description on the geometry for skull and scalp boundaries.
- s031_d10_bem.cond: the conductivity of materials between boundaries
- s031_d10_bem.geom: a wrapper file for boundary geometries.


## 3. Generate the forward solution by OpenMEEG 

Use the following commands to generate the forward soluation for left and right hemispheres.

```
om_assemble -HeadMat s031_d10_bem.geom s031_d10_bem.cond s031_d10.hm 
om_assemble -DSM s031_d10_bem.geom s031_d10_bem.cond s031_d10-lh.dip s031_d10-lh.dsm brain (565.551 s.)
om_assemble -DSM s031_d10_bem.geom s031_d10_bem.cond s031_d10-rh.dip s031_d10-rh.dsm brain (592.472 s.)
om_assemble -h2ipm s031_d10_bem.geom s031_d10_bem.cond s031_d10.seeg  s031_d10.h2ipm
om_assemble -ds2ipm s031_d10_bem.geom s031_d10_bem.cond s031_d10-lh.dip s031_d10.seeg seeg-lh.ds2ipm
om_assemble -ds2ipm s031_d10_bem.geom s031_d10_bem.cond s031_d10-rh.dip s031_d10.seeg seeg-rh.ds2ipm

om_minverser s031_d10.hm s031_d10.hm_inv

om_gain -InternalPotential s031_d10.hm_inv s031_d10-lh.dsm s031_d10.h2ipm seeg-lh.ds2ipm s031_d10-lh.gain.mat
om_gain -InternalPotential s031_d10.hm_inv s031_d10-rh.dsm s031_d10.h2ipm seeg-rh.ds2ipm s031_d10-rh.gain.mat

```
Succcessful calculation gives you two Matlab data files for the forward solution with the source space in left (s031_d10-lh.gain.mat) and right (s031_d10-rh.gain.mat) hemispheres. 

