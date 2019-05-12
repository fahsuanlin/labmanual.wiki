**NOTE:** These are data processing scripts for the EEG concurrently recorded inside the MEG system, a Yokogawa system with 157 gradiometers, at Academia Sinica. The data were collected on April 10 2019 using an auditory odd-ball paradigm on a healthy subject. The working directory is ```/Users/fhlin_admin/workspace/sinica_meg/041019/analysis```.


## 1. Create evoked fields
[[This script file](https://github.com/fahsuanlin/labmanual/blob/master/scripts/read_erp_041019.m)] calculates the evoked potentials. It reads for files associated with the "aep_1" experiment (```../EEG_data/aep_1.vhdr```, ```../EEG_data/aep_1.vmrk```, and ```../EEG_data/aep_1.eeg```). ERP associated with three triggers coded with 112, 116, and 120 were read. The EEG channels are between rows 1 and 32.

## 2. Examine evoked fields
### Examine evoked fields on a 2D plot 
[[This script file](https://github.com/fahsuanlin/labmanual/blob/master/scripts/show_erp.m)] shows the evoked potentials (from "erp_avg_outside.mat" with the third "120" trigger) at all EEG channels over a 2D plane. It calls ```etc_plotEF_kit.m```. It needs ```eeg_fwd_prep_042319.mat``` to get the positions for each EEG sensor.

You can click each sub-plot to enable a separate and enlarged plot of the selected channel.

[[https://github.com/fahsuanlin/labmanual/blob/master/images/sinica_meg_041019_erp_2D_annot.png]]

## 3. Prepare brain/head geometries
These are done with FreeSurfer and MNE. Remember to source the necessary FreeSurfer environment setup and set the environment variable $SUBJECTS_DIR accordingly first.

```
> mne_setup_mri --subject 041019
> mne_setup_source_space --subject 041019 --spacing 5
> mne_watershed_bem --subject 041019

```
Then create links to surface files created by the watershed algorithm.

```
> cd $SUBJECTS_DIR/041019/bem
> ln -s watershed/041019_inner_skull_surface inner_skull.surf
> ln -s watershed/041019_outer_skull_surface outer_skull.surf
> ln -s watershed/041019_outer_skin_surface outer_skin.surf
```


## 4. Co-register between MRI and EEG sensors 
[[This script file](https://github.com/fahsuanlin/labmanual/blob/master/scripts/eeg_mri_coregister_042319.m)] co-registers the location between a head and EEG sensors. It gets the head shape from the outer-skin surface, calculated by the watershed algorithm using mne_watershed_bem in FreeSurfer/MNE. EEG sensor locations described in the files, where "file_elec_loc"  (```../digitizers/neuroscan/LJY.eps```) and "file_elec_name" (```../digitizers/neuroscan/LJY.ela```) give the EEG sensor locations and names, respectively.

. It creates a head model data file (```eeg_fwd_prep_042319.mat``` in this example) first.

You can click "k" to enable the manual registration GUI to move MEG sensors and HPI coils around the head.

[[https://github.com/fahsuanlin/labmanual/blob/master/images/eeg_mri_register_before.png]]

Upon completing the registration, remember to export the relative positions of EEG sensors to the data file (```eeg_fwd_prep_042319.mat``` in this example) by clicking the "export..." button.

[[This script file](https://github.com/fahsuanlin/labmanual/blob/master/scripts/show_eeg_mri_coregister.m)] displays the result of MRI-MEG sensor co-registration.

[[https://github.com/fahsuanlin/labmanual/blob/master/images/eeg_mri_register_after.png]]

### Examine evoked fields on a head model 
With a prepared head model, [[This script file](https://github.com/fahsuanlin/labmanual/blob/master/scripts/show_erp_scalp.m)] shows the evoked response (from "erf_041019.mat" with the first trigger) at all MEG channels over a head. It calls ```etc_render_topo.m```. It needs the file (```eeg_fwd_prep_032819.mat```) for the description of head model, MEG channel names, and MEG channel location.

[[https://github.com/fahsuanlin/labmanual/blob/master/images/sinica_meg_041019_erf_topo_annot.png]]


## 5. Reduce the resolution of skull and scalp surfaces for efficient forward model calculation
Then, we *decimate* the surfaces into lower resolution in order to save subsequent computational time.

```
> mris_decimate -d 0.1 inner_skull.surf inner_skull_d10.surf
> mris_decimate -d 0.1 outer_skull.surf outer_skull_d10.surf
> mris_decimate -d 0.1 outer_skin.surf outer_skin_d10.surf
```

## 6. Prepare files for forward solution calculation 
[[This script file](https://github.com/fahsuanlin/labmanual/blob/master/scripts/make_bem_d10_042319.m)] prepares files needed for forward calculation using OpenMEEG. It uses the files from FreeSurfer/MNE to generate source space description and geometries for inner skull, outer skull, and outer skin. MEG sensor locations are described in the file ```meg_fwd_prep_042319.mat``` as the variable "file_meg_mat".

An image showing inner skull, outer skull, and outer skill geometries, as well as source points (in red) and MEG sensor locations (in blue) will be shown. Note that each MEG sensor location has *two* dots, because this is a system of 157 gradiometers, each of which has two magnetometer 5-mm apart. One blue dot represents on magnetometer.

[[https://github.com/fahsuanlin/labmanual/blob/master/images/meg_forward_prep.png]]

Generated files are:
- 041019_d10-{lh, rh}.dip: the dipole current source (3 orthogonal directions at each location)
- 041019_d10.squids: locations and orientation of MEG senesors
- scalp.tri, skull.tri, cortex.tri: description on the geometry for skull and scalp boundaries.
- 041019_d10_bem.cond: the conductivity of materials between boundaries
- 041019_d10_bem.geom: a wrapper file for boundary geometries.

## 7. Calculate the forward model.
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
om_gain -MEG 041019_d10.hm_inv 041019_d10-lh.dsm 041019_d10.h2mm 041019_d10-lh.ds2mm lh_gain.mat
om_gain -MEG 041019_d10.hm_inv 041019_d10-rh.dsm 041019_d10.h2mm 041019_d10-rh.ds2mm rh_gain.mat

```
Successful calculation gives you two Matlab data files for the forward solution with the source space in left (041019_d10-lh.gain) and right (041019_d10-lh.gain) hemispheres. 

## 8. Prepare the forward solution for source modeling 
[[This script file](https://github.com/fahsuanlin/labmanual/blob/master/scripts/make_meg_fwd_042319.m)] prepares a Matlab data by combining the forward solution generated by OpenMEEG and other information, such as source locations, orientations, indices (used by FreeSurfer), and SEEG contact names. You need to provide the following:

- file_fwd: a cell array of the forward solution generated by OpenMEEG.
- file_source_fif: the source space described by MNE (e.g., 041019-5-src.fif)

Successful preparation gives you a Matlab data files (e.g., meg_fwd_042319.mat).

## 9. Estimate sources by minimum-norm estimates
[[This script file](https://github.com/fahsuanlin/labmanual/blob/master/scripts/make_mne_042319.m)] calculates the minimum-norm estimates of the MEG data. It needs the following:
- file_fwd: the prepared forward solution Matlab data file (see step 8).
- file_erf: the evoked response file (see step 1).

Successful execution generates two STC files, each of which describes the significance of current dipole strength over time for left and right hemispheres, for each condition.

## 10. Examine minimum-norm estimates
[[This script file](https://github.com/fahsuanlin/labmanual/blob/master/scripts/show_mne_042319.m)] helps you examine the distribution and time courses of the significance of the estimated current over the cortex.

[[https://github.com/fahsuanlin/labmanual/blob/master/images/meg_mne_042319.png]]