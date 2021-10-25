Here are collections of useful scripts for rendering data

## Render surface and volumes of MNI brain (fsaverage)

```
close all; clear all;

mri=MRIread('/Applications/freesurfer/subjects/fsaverage/mri/T1.mgz'); %for MAC/Linux

etc_render_fsbrain('surf','orig','hemi','rh','subject','fsaverage','vol',mri,'overlay_vol',mri,'overlay_threshold',[50 200]); 

return;
```