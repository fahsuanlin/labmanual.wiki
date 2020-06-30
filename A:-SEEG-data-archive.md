# Project root

All data are currently stored at `/space/maki7/1/nissen_eegmri`. This will be taken as the `ROOT`.

# SEEG project folder

Inside `ROOT`, `tasked_seeg` is the folder to store SEEG data, including raw data and processed data. There are four folders within `ROOT/tasked_seeg`:
##  `anaeeg`
This folder includes sub-folders named after **projects**, such as `AV`, `MOTOR`, and `Tone`. These are the **EEG analysis** results, including both preprocessing (such as `ROOT/anaeeg/Tone/preprocessing`) and analyses after processing (such as ERP at `ROOT/anaeeg/Tone/erp` and source modeling at `ROOT/anaeeg/Tone/source_modeling_wb`).
### Folder `freesurfer`
This is the folder to store the FreeSurfer reconstructions using MRI obtained **before** and **after** electrode implantation. For subject, for example, s041, these are folder `s041` and `s041_post`, respectively.

There is also `s041_contact_loc` folder, which stores the electrode contact locations in native **pre-surgery MRI** space. This procedures are described [here](https://github.com/fahsuanlin/fhlin_toolbox/wiki/SEEG:-register-electrodes-to-MRI) and [here](https://github.com/fahsuanlin/fhlin_toolbox/wiki/SEEG:-register-electrodes-to-MRI-(II)).

##  `anaimag`
This folder includes sub-folders named after **projects**, such as `freesurfer`, `AV`, and `Tone`. These are the **image analysis** results, including FreeSurfer reconstructions (such as `ROOT/anaimag/freesurfer`) and analyses for each project (such as the project "AV" at `ROOT/anaimag/AV/`).
##  `rawdata`
This folder includes sub-folders named after **patients**, such as `s041`, `s045`, and `s047`. These are raw **NII** files from the hospital. All files from the same patients are stored in one sub-folder. NII files include pre-surgery MRI (`0_Pre-SEEG data` folder), post-surgery MRI (`4_Post-SEEG images`), post-surgery CT (`4_Post-SEEG images`), and other clinically relevant texts, images, data.
##  `raweeg`
This folder includes sub-folders named after **patients**, such as `s041`, `s045`, and `s047`. These are raw **SEEG** files from the hospital. All files from the same patients are stored in one sub-folder.