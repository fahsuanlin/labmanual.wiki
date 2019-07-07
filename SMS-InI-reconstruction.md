These are routines for SMS-InI data analysis. These scripts were tested based on data at 
## 1 convert meas.dat into Matlab

The following is the content of the [[script file](https://github.com/fahsuanlin/labmanual/blob/master/scripts/smsini_meas2mat_32ch.m)]. This procedure converts the MRI raw data (from TWIX on the MRI console) into Matlab format. Note that in the SMS-InI acquisition, it has a "reference scan" and a few "accelerated scans". Both are needed for successful reconstructions.

```
>>close all; clear all;
>>addpath(genpath('/autofs/space/maki6_001/users/eva/toolbox/tool_mb_recon/'));
>>pdir=pwd;
>>subfolder_for_meas='32ch';
>>run_recon_mb_vbvd('/space/maki7/users/fhlin/smsini_array_nccu/063019/meas/32ch_TWIX/',sprintf('%s/%s/',pdir,subfolder_for_meas));
```

## 2 convert Matlab data into reference scan data and accelerated scan data

### 2.1 convert to the reference scan
Run [[script file](https://github.com/fahsuanlin/labmanual/blob/master/scripts/smsini_make_ref_32ch.m)]. Note that the reference scan was 4 x 4 x 4 mm^3. If not, these numbers should be changed accordingly.

### 2.2 reconstruct accelerated data into whole-brain images
Run [[script file](https://github.com/fahsuanlin/labmanual/blob/master/scripts/smsini_make_acc_32ch.m)]. This procedure also converts the reconstructed whole-brain images into a template subject. Here the subject 'fsaverage' from FreeSurfer was used as the target subject.

## 3 Prepare the stimulus onsets
This procedure is to prepare a few "paradigm files", each of which describes the onset of different stimuli. These files will be used for subsequent event-related hemodynamic response estimation by the General Linear Model. [[An example script file](https://github.com/fahsuanlin/labmanual/blob/master/scripts/make_soa_32ch.m)] is included here for your reference.

## 4 Estimate event-related hemodynamic response by the General Linear Model. 
Use [[this script file](https://github.com/fahsuanlin/labmanual/blob/master/scripts/fmri_soa_glm_32ch.m)] to estimate the hemodynamic responses and their statistical inferences.

## Aux. Estimate time-domain signal-to-noise ratio (tSNR)
Use [[this script file](https://github.com/fahsuanlin/labmanual/blob/master/scripts/tsnr_32ch.m)] to estimate the tSNR of the SMS-InI data. The results can be displayed by using [[this script file](https://github.com/fahsuanlin/labmanual/blob/master/scripts/show_tsnr.m)].


