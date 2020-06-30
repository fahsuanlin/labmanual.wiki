# Project root

All data are currently stored at `/space/maki7/1/nissen_eegmri`. This will be taken as the `ROOT`.

# SEEG project folder

Inside `ROOT`, `tasked_seeg` is the folder to store SEEG data, including raw data and processed data. There are four folders within `ROOT/tasked_seeg`:
##  `anaeeg`
This folder includes sub-folders named after **projects**, such as `AV`, `MOTOR`, and `Tone`. These are the **EEG analysis** results, including both preprocessing (such as `ROOT/anaeeg/Tone/preprocessing`) and analyses after processing (such as ERP at `ROOT/anaeeg/Tone/erp` and source modeling at `ROOT/anaeeg/Tone/source_modeling_wb`).
##  `anaimag`
This folder includes sub-folders named after **projects**, such as `freesurfer`, `AV`, and `Tone`. These are the **image analysis** results, including FreeSurfer reconstructions (such as `ROOT/anaimag/freesurfer`) and analyses for each project (such as the project "AV" at `ROOT/anaimag/AV/`).
##  `rawdata`
This folder includes sub-folders named after **patients**, such as `s041`, `s045`, and `s047`. These are raw **NII** files from the hospital. All files from the same patients are stored in one sub-folder. NII files include pre-surgery MRI (`0_Pre-SEEG data` folder), post-surgery MRI (`4_Post-SEEG images`), post-surgery CT (`4_Post-SEEG images`), and other clinically relevant texts, images, data.
##  `raweeg`
This folder includes sub-folders named after **patients**, such as `s041`, `s045`, and `s047`. These are raw **SEEG** files from the hospital. All files from the same patients are stored in one sub-folder.