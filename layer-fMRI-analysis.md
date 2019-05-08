## 1. Expand the cortical surfaces between white/gray matter boundary and pial surface boundary

Run the following commands to get 9 intermediate equi-spaced surfaces between gray/white matter boundary (?h.white) and gray matter/pial surface boundary (?h.pial).

```
> mris_expand -thickness rh.white 0.1 rh.gray01
> mris_expand -thickness rh.white 0.2 rh.gray02
> mris_expand -thickness rh.white 0.3 rh.gray03
> mris_expand -thickness rh.white 0.4 rh.gray04
> mris_expand -thickness rh.white 0.5 rh.gray05
> mris_expand -thickness rh.white 0.6 rh.gray06
> mris_expand -thickness rh.white 0.7 rh.gray07
> mris_expand -thickness rh.white 0.8 rh.gray08
> mris_expand -thickness rh.white 0.9 rh.gray09
```
## 2. Register between EPI data and individual's anatomical MRI
Use "bbregister" in FreeSurfer to register between EPI and anatomical MRI.

Here the example script uses fMRI volume "ruras039_MURun1.nii" and registers it to the brain surface of subject "s039". 

```
bbregister --frame 1 --s s025 --mov rura180722_PtTseng_MURun1.nii --rh-only --init-reg bb_register_init.dat --reg bb_register_01.dat --bold


```

**NOTE** EPI data should be pre-processed (off-resonance corrected; motion-corrected; slice-timing corrected; spatially smoothed).

The initialized registration is the key! Here we use "bb_register_ini.dat", which is like this:

```
s025
1.000000
1.000000
0.150000
0 1 0 0
1 0 0 0
0 0 -1 0
0 0 0 1
round
```
This data has 1.5 mm slice thickness. Change this number accordingly based on your acquisition.

This initial registration is strongly recommended to be updated by using the following script with tkregister2 or FreeView

```
tkregister2 --mov rura180722_PtTseng_MURun1_frame001.nii --reg bb_register_init.dat --surf



tkregisterfv --mov rura180722_PtTseng_MURun1_frame001.nii --reg bb_register_init.dat --surf

```

## 3. Paint the fMRI data onto individual surface of a specific depth
```
> mri_vol2surf --src TonotopicMap.nii  --srcreg register.dat --hemi rh --surf white --out TonotopicMap-rh-white.w --out_type paint
> mri_vol2surf --src TonotopicMap.nii  --srcreg register.dat --hemi rh --surf gray01 --out TonotopicMap-rh-gray01.w --out_type paint
> mri_vol2surf --src TonotopicMap.nii  --srcreg register.dat --hemi rh --surf gray02 --out TonotopicMap-rh-gray02.w --out_type paint
> mri_vol2surf --src TonotopicMap.nii  --srcreg register.dat --hemi rh --surf gray03 --out TonotopicMap-rh-gray03.w --out_type paint
> mri_vol2surf --src TonotopicMap.nii  --srcreg register.dat --hemi rh --surf gray04 --out TonotopicMap-rh-gray04.w --out_type paint
> mri_vol2surf --src TonotopicMap.nii  --srcreg register.dat --hemi rh --surf gray05 --out TonotopicMap-rh-gray05.w --out_type paint
> mri_vol2surf --src TonotopicMap.nii  --srcreg register.dat --hemi rh --surf gray06 --out TonotopicMap-rh-gray06.w --out_type paint
> mri_vol2surf --src TonotopicMap.nii  --srcreg register.dat --hemi rh --surf gray07 --out TonotopicMap-rh-gray07.w --out_type paint
> mri_vol2surf --src TonotopicMap.nii  --srcreg register.dat --hemi rh --surf gray08 --out TonotopicMap-rh-gray08.w --out_type paint
> mri_vol2surf --src TonotopicMap.nii  --srcreg register.dat --hemi rh --surf gray09 --out TonotopicMap-rh-gray09.w --out_type paint
> mri_vol2surf --src TonotopicMap.nii  --srcreg register.dat --hemi rh --surf pial --out TonotopicMap-rh-pial.w --out_type paint
```