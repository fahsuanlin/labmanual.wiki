## 1. Introduction
These are part of the fMRI in an perspective-taking experiment, where four movies (two themes x two perspectives) were shown to participants. Movie themes were Junk Food Consumption (F) and Pet Abandonment (P). Each movie theme had two versions of movies: either in the first-person or third-person perspective. In addition to fMRI data, each participant also gave their subjective ratings on different questionnaires. Data were collected with supports from Drs. Wen-Jui Kuo (Institute of Neuroscience, National Yang Ming Chiou Tung University) and Ching-Ching Chang (Humanity and social science center, Academia Sinica).

The goal is to predict answers to questionnaires (behaviors) based on individual participant's fMRI data. We are interested in the Partial Least Squares (PLS) regression method. A good review on Partial Least Squares analysis is [[here](https://www.sciencedirect.com/science/article/abs/pii/S1053811910010074)]. The robust PLS has been implemented [[here](https://github.com/mwgeurts/libra)].

### Participants
Eighteen healthy participants (age: 23 +/- 2.3 years; nine female) gave written informed consents before participating in the study. 

### Experiment design
Four tailored movie clips were presented to participants. Movies consisted of two themes (“Junk Food Consumption” (F), and Pet Abandonment” (“P”)) in two perspectives (first-person (“1”) and third-person perspective (“3”)). In the following, we used “F1” and “P1” denoting the condition of showing movies “F” and “P” in the first-person perspective, respectively. “F3” and “P3” denoted the condition of showing movies “F” and “P” in the third-person perspective, respectively. 
　　　“Junk Food Consumption” (F) described a young female video blogger enjoyed eating “junk food”, which eventually led to lipid plagues in vessel and induced a heart attack. The actress fainted during her live streaming and needed assisted living afterward. “Pet Abandonment” (P) described a puppy adopted by a young couple. The actress decided to abandon the dog after breaking up the relationship. Days after the pet abandonment, the actress regretted and decided to look for the dog but in vain. 
	Two movies were filmed for each theme by the same crew in either first-person (1st pp) or third-person perspective (3rd pp). The movie director carefully controlled the duration of scenes in each movie such that the duration of each theme matched between two perspectives without compromising the flow of story-telling. The durations of movies were around 200 s. 

After viewing each movie clips inside MRI, participants were instructed to answer two questions in a 10-point Likert scale (1: least agreeable; 10: most agreeable). The first question (Q1) asked the degree of persuasiveness of the movie clips (F: Junk food consumption should be avoided; P: Pet abandonment is not acceptable). The second question (Q2) evaluated the subjective prediction on the related behaviors (F: I will avoid junk food consumption; P: I will not abandon my pets).

### MRI collection
All MRI data were measured on a 3T MRI scanner using a 64-channel head-neck receiver coil array (Skyra, Siemens, Erlangen, Germany). Structural images were acquired with the magnetization-prepared rapid gradient echo (MPRAGE) pulse sequence (repetition time TR =2530 ms, echo time TE = 3.03 ms, isotropic voxel resolution = 1 mm, field of view FOV = 256 mm, flip angle = 7o, matrix size = 224 256, generalized auto-calibrating partial parallel acquisition (GRAPPA) acceleration factor = 2). Functional images were acquired with T2*-weighted echo-planar imaging (EPI) (TR/TE = 2400/30 ms, FOV = 216 mm, flip angle = 90°, number of slices = 42, resolution = 3 mm x 3 mm x 3 mm, GRAPPA acceleration = 2). EPI lasted for the duration of each movie.



EEG data can be accessed by [[University of Toronto OneDrive folder](https://utoronto-my.sharepoint.com/:f:/r/personal/fahsuan_lin_utoronto_ca/Documents/public_data/perspective?csf=1&web=1&e=faB09h)].

[[https://github.com/fahsuanlin/labmanual/blob/master/images/basketball_scenes_121721_composite_annot.png]]




