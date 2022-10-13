Music is a potent means in shaping our emotion, perception, and cognition. We attempt to elucidate the neural substrates of music perception by high spatiotemporal recording of neuron populations using stereo-electroencephalography (SEEG), an invasive procedure to delineate epileptic onset zones in medically refractory patients.  Here are representative recordings from a few patients and the presented musical pieces. These data can disclose how brain activity is orchestrated with the acoustic inputs.

### Experiment design
All patients and participants joined this study with written informed consents after the approval of the Institute Review Board of Taipei Veteran General Hospital. Auditory stimulus including three songs (Song 1: “Doraemon” theme song, Song 2: “Brahms Piano Concerto No. 1”, and Song 3: “Lost stars” from Adam Levine). Each participant listened to each song twice in a randomized order.

[[https://github.com/fahsuanlin/labmanual/blob/master/images/music_stimuli.png]]

The acoustic stimuli are here:

| [Doraemon theme](https://utoronto-my.sharepoint.com/:u:/g/personal/fahsuan_lin_utoronto_ca/Ed7CM6-U5XVBjXXeRANeS_YBV4hpEfNG5XSiL5sEgxxX9A?e=vSQQTB) |  [Brahams Piano Concerto No. 1](https://utoronto-my.sharepoint.com/:u:/g/personal/fahsuan_lin_utoronto_ca/ETpkd5jhmSFFu6wNVIoeW0YBK10SLqeOyD5J7Et2INkFwQ?e=KnnKjC)  |  [Lost stars](https://utoronto-my.sharepoint.com/:u:/g/personal/fahsuan_lin_utoronto_ca/EQvPAaXxLjFGkhC6hT-nMDwBCpXkJa1h3lndYnehw6L-0A?e=YpKbJx)  |
| ------------- |------------------| ------------------------------|


### SEEG collection
Electrophysiological responses were measured from six epilepsy patients by stereotactic electroencephalography (sEEG). All patients had an electrode (Ad-Tech Medical Instrument, Oak Creek, WI, USA) with up to eight contacts (5 mm separation) at the temporal lobe. Pre-surgery and post-surgery structural MRI’s were obtained from patients to identify electrode and contacts locations. The same three songs were presented to each patient, who listened to each song twice in a randomized order.


### MRI collection
MRI data were acquired on a 3T MRI systems (Skyra, Siemens) with a 32-channel whole-head coil array. Structural images were acquired with MPRAGE in a 1-mm isotropic resolution before and after electrode implantation. 

| Patient       | SEEG data (Matlab)    |  Electrode locations   (Matlab)       |  Pre-implantation MRI (FreeSurfer) | Post-implantation MRI (FreeSurfer)  |
| ------------- |:-------------:| -----------------------------:|-----------------------------:|:-------------------------:|
| s025          | [SEEG data](https://utoronto-my.sharepoint.com/:u:/g/personal/fahsuan_lin_utoronto_ca/EcH2EpJyn-tMj-ogldnOfaUBgkqE2dvNQN552pIxDSNV8g?e=iQy7yN)|  [Electrode locations ](https://utoronto-my.sharepoint.com/:u:/g/personal/fahsuan_lin_utoronto_ca/EY9s2oskgMFEvsWC25AqxWYBGqqCLxsjEYuo1gnckyzj_Q?e=KAyKav) | [Pre-implantation MRI](https://utoronto-my.sharepoint.com/:u:/g/personal/fahsuan_lin_utoronto_ca/EW6sGHsYVX9Nm0a6ximSZL8BfzWgaawgSWfHp8EnioqlFA?e=1v98Zl) | [Post-implantation MRI ](https://utoronto-my.sharepoint.com/:u:/g/personal/fahsuan_lin_utoronto_ca/ESHPmcdxqelJhp59Z7ripRgB4H-PUxxVx0L845Smp8KThw?e=75cwau) |
| s031          | [SEEG data](https://utoronto-my.sharepoint.com/:u:/g/personal/fahsuan_lin_utoronto_ca/Ecfrd7NLWyNPvlcGaMq13JUBKSV3B5k5p88hkukIxrGpIw?e=gxwl8g)|  [Electrode locations ](https://utoronto-my.sharepoint.com/:u:/g/personal/fahsuan_lin_utoronto_ca/EbIKTZYilcBLj2pdVAdGgAUBJKZ4rYWJC8NxiPdpaNsmdA?e=Zoi4oe) | [Pre-implantation MRI](https://utoronto-my.sharepoint.com/:u:/g/personal/fahsuan_lin_utoronto_ca/EQ3LkNdLH9dJtibOkz_a-7IBjk_ZmVBiDurmHpk0wyZV7w?e=jUE3or) | [Post-implantation MRI](https://utoronto-my.sharepoint.com/:u:/g/personal/fahsuan_lin_utoronto_ca/EW21PeoYP5BIpIukraUMO2kBkWeXQw8P9KlrXH1CeoQAfg?e=swy6vf) |
| s035          | [SEEG data](https://utoronto-my.sharepoint.com/:u:/g/personal/fahsuan_lin_utoronto_ca/EUZqXW4GiZVPqxJydI4fW5ABgkPAvOUhc5yOwcx-1_ZIIA?e=34gYNN)|  [Electrode locations ](https://utoronto-my.sharepoint.com/:u:/g/personal/fahsuan_lin_utoronto_ca/EWOI0rxUkchPoO6aTn6SERABEOY0YwZbx4q7BIFvexakgA?e=ba7grS) | [Pre-implantation MRI](https://utoronto-my.sharepoint.com/:u:/g/personal/fahsuan_lin_utoronto_ca/EZL8HG2mjrhGjqjFZvUZRfoB3T0SQvkttWY3vVO-ZkycfA?e=2odCB7) | [Post-implantation MRI](https://utoronto-my.sharepoint.com/:u:/g/personal/fahsuan_lin_utoronto_ca/EX7Df47Di3lLqxzVI_u9oGYBin3IyC87n_52HRhFHE8QhA?e=IodMQB) |


The SEEG data consists of variable `erf_all`, which includes the SEEG measurements in six measurements (three songs; two repetition). For example, the field `trig_str` "D1" indicates the measurements for Doraemon theme for the first listening. There are "D" (Doraemon theme), "B" (Brahams piano concerto), and "L" (Lost stars) with either "1" (first listening) or "2" (second listening) post-fix. The `erf` field is a 2D matrix (n_channel x n_time points) storing the SEEG data. Electrode and contact names are stored in `name` field. A time vector for the SEEG measurement is stored in the `timeVec` field.


The electrode locations are stored in the `electrode` variable.  For each electrode, there are `name`, `spacing`, `n_contact`, and `coord` fields for each electrode for its name, spacing between contacts (in mm), the number of contacts on the electrode, and coordinates, respectively. The coordinates are in FreeSurfer surface coordinates for each patient. See [this page](https://github.com/fahsuanlin/labmanual/wiki/01.-FreeSurfer-coordinate-system) for coordinate transformation. To render eletrode contacts on the **pre-implantation** FreeSurfer MRI model, please consult [this script](https://github.com/fahsuanlin/labmanual/blob/master/scripts/show_electrode_preop_mri_direct.m), which shows the patient `s035` brain surface with electrodes. Electrodes and view navigation can be enabled by click `e` and `g` keys over the brain visualization window, respectively.


[[https://github.com/fahsuanlin/labmanual/blob/master/images/s035_brain_electrodes.png]]
