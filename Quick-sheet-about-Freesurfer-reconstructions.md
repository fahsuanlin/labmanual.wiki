

## file structure

An environment variable $SUBJECTS_DIR should be set first. Within the subject folder, files are organized as the following:
***
SUBJECTS_DIR
- subject 0001
  - mri 
    - transforms
    - orig 
  - surf 
  - label 
  - bem
  - stats 
  - scripts
  - tmp
  - trash 
  - touch
- subject 0002
- subject 0003

***

## file formats

Freesurfer reconstructions use different file formats for different purposes

- .mgz, .mgh: brain volume images (3D); typically within `mri` folder
- lh.xxxx, rh.xxxx: brain surface models and information; typically within `surf` folder

## Some details for each folder

**NOTE** useful page [here](https://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial/OutputData_freeviewV6.0).

- mri
  - orig.mgz: the MRI used for reconstructing everything
[[https://github.com/fahsuanlin/labmanual/blob/master/images/fs_orig.png]]
  - T1.mgz: the MRI after intensity normalization (and other correction)
[[https://github.com/fahsuanlin/labmanual/blob/master/images/fs_t1.png]]
  - brain.mgz: brain volume after skull stripping
[[https://github.com/fahsuanlin/labmanual/blob/master/images/fs_brain.png]]
  - wm.mgz: white matter volume
[[https://github.com/fahsuanlin/labmanual/blob/master/images/fs_white.png]]
  - aseg.mgz: brain segmentation labels
[[https://github.com/fahsuanlin/labmanual/blob/master/images/fs_aseg.png]]
  - orig.mgz: the input MRI volume for FreeSurfer reconstruction
[[https://github.com/fahsuanlin/labmanual/blob/master/images/fs_orig.png]]

- surf
  - ?h.pial: pial surface model
[[https://github.com/fahsuanlin/labmanual/blob/master/images/fs_surf_pial.png]]
  - ?h.smoothwm: white-gray matter boundary surface model
[[https://github.com/fahsuanlin/labmanual/blob/master/images/fs_surf_smoothwm.png]]
  - ?h.inflated: inflated brain surface model
[[https://github.com/fahsuanlin/labmanual/blob/master/images/fs_surf_inflated.png]]
  - ?h.sphere: spherical brain surface model
[[https://github.com/fahsuanlin/labmanual/blob/master/images/fs_surf_sphere.png]]
  - ?h.curv: local curvature
- label
  - ?h.aparc.annot: ROIs for cortical parcellation
- stats
  - brainvol.stats: brain volume information
- bem
  This folder is typically used in EEG/MEG source modeling to store Boundary Element Model data.



```
close all; clear all;

mri=MRIread('/Applications/freesurfer/subjects/fsaverage/mri/T1.mgz'); %for MAC/Linux

etc_render_fsbrain('surf','orig','hemi','rh','subject','fsaverage','vol',mri,'overlay_vol',mri,'overlay_threshold',[50 200]); 

return;
```

## Render SEEG source modeling movies with electrodes (arbitrary colors)
[[This script file](https://github.com/fahsuanlin/labmanual/blob/master/scripts/render_seeg_wb_dspm_cc_fus_target_e4_raw_032322.m)]
[[https://github.com/fahsuanlin/labmanual/blob/master/images/seeg_wb_mne_cc_fus_target_e4_raw_032322_fus_stim_mne_sos_dspm_trial001_lat_lh_f0011.png]]
