## Introduction
[Human Connectome Project (HCP)](https://www.humanconnectome.org) provides open-access neuroimaging data, including structural and functional magnetic resonance imaging (MRI) and magnetoencephalography (MEG) data. Quite many studies have been published using these data, particularly those recorded in the resting state.

Here are descriptions of downdloaded and prepared data for our exploration.

## Data 


### Location

- Sunnybrook server: Data are at /space_lin1/hcp.
- NCCU server:  Data are at /space/maki9/users/fhlin/hcp.

### Contents
Up to September 2023, we have downdloaded the following data:

- structural MRI with FreeSurfer reconstruction
- resting-state fMRI
- working memory task fMRI
- emotion task fMRI
- social task fMRI

### Folder structures
Each subject in the HCP has a 6-digit identifier. Preprocessed fMRI data were stored in the folder named after each identifier. For example, subject 100206 has a folder named as 100206 with the following sub-folders.

> 100206 
>> Preprocessed
>>
>> 
> 1003xx
> subjects
>> 100206
>> 1003xx


## File access
### reading
FreeSurfer reconstructions for each subject was stored in folders inside `subjects`. Refer to [this page] about FreeSurfer reconstruction.
