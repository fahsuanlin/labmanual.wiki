## Login

Start a ttyd session

```
dx login

dx run ttyd --instance-type mem2_ssd1_gpu_x16
```
<details>

<summary> Matlab installation </summary>

## Matlab installation



[UKB-RAP page](https://community.ukbiobank.ac.uk/hc/en-gb/articles/24999460813597-Working-with-MATLAB) for using Matlab.

### To get Matlab docker container:

```
docker pull mathworks/matlab-deep-learning:r2022b
```

### To start Matlab docker container with access to project data:

```
docker run --gpus all -it \
  -p 8080:6080 \
  --shm-size=40gb \
  -v /mnt/project/Bulk:/mnt/project/Bulk:ro \
  mathworks/matlab-deep-learning:r2022b \
  -vnc

```

</details>

<details>

<summary> toolbox installation </summary>

### Install toolbox from Github (fhlin_toolbox)

Create a file at, for example, /root/

```
toolboxRoot  = fullfile(getenv('HOME'),'toolbox');
if ~exist(toolboxRoot,'dir'), mkdir(toolboxRoot); end

zipUrl       = 'https://github.com/fahsuanlin/fhlin_toolbox/archive/refs/heads/master.zip';
zipFile      = fullfile(toolboxRoot,'fhlin_toolbox.zip');

% Download and unzip
websave(zipFile, zipUrl);
unzip(zipFile, toolboxRoot);
delete(zipFile);

% Add to path and save it
addpath(genpath(fullfile(toolboxRoot,'fhlin_toolbox-master')));
savepath;
```
</details>

<details>

<summary> save docker container </summary>

### Save docker container

- find active docker image

```
docker ps -a
```


```
docker commit 87eeb3aa26ba mathworks/matlab-deep-learning:fhlin
```
</details>

<details>

<summary> FSL installation </summary>
## FSL installation

### Create a Dockerfile to install FSL

- Write a file `Dockerfile` at /root with the following content.

```

FROM mathworks/matlab-deep-learning:fhlin_freesurfer

# 1) ensure we're root so apt has permission to write under /var/lib/apt
USER root

# 2) install prerequisites
RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      wget bzip2 ca-certificates python3 \
 && rm -rf /var/lib/apt/lists/*

# 3) ...now install FSL however you like (NeuroDebian or the official installer)...

# 4) switch back to the non-root user for running MATLAB
USER ${NB_USER}
```

- Install FreeSurfer

```
docker build -t matlab-fhlin_freesurfer_fsl-image .
```

- Update the docker container with FreeSurfer

```
docker ps -a

docker commit 3f2ea1b6c9f2 myuser/matlab-fsl:fhlin_freesufer_fsl

docker save -o matlab-fsl-fhlin_freesufer_fsl.tar myuser/matlab-fsl:fhlin_freesufer_fsl
```

- Save the updated docker container in the project for future use.
```
dx upload matlab-fsl-fhlin_freesufer_fsl.tar
```

- Save a copy of `Dockerfile` file to project
```
dx upload DockerFile
```
Now `Dockerfile` should be at the project root.

</details>

## Run with data and FreeSurfer/FSL

### Pull docker container from cloud.

```
docker load < /mnt/project/matlab-fsl-fhlin_freesufer_fsl.tar

docker load < /mnt/project/matlab-fsl-full-20250705.tar

docker load < /mnt/project/my-fsl-image.tar
```

### Run with data access and FreeSufer.

<details><summary> </summary>

```
docker run --gpus all -it \
  -p 8080:6080 \
  --shm-size=40gb \
  -v /mnt/project:/mnt/project:ro \
  mathworks/matlab-deep-learning:fhlin_freesufer_fsl \
  -vnc
```
</details>

### Run with data access, FreeSurfer, and FSL

<details><summary> </summary>
```
docker run --gpus all -it \
  -p 8080:6080 \
  --shm-size=40gb \
  -v /mnt/project:/mnt/project:ro \
  myuser/matlab-fsl:fhlin_freesufer_fsl \
  -vnc
```

</details>

### Run with data access, FreeSurfer, and FSL (in command line)

<details><summary> </summary>

```
docker run --gpus all -it \
  --shm-size=40gb \
  -v /mnt/project:/mnt/project:ro \
  myuser/matlab-fsl:fhlin_freesufer_fsl \
  matlab -nodesktop -nosplash
```
Only /mnt is writable. Do any file i/o there and by the end of the session, upload back to UKB RAP:

```
dx upload file_to_be_kept
```

</details>

### Run with data access, freeSurfer, and FSL (in command line with persistent file I/O)

- create a folder to write. This folder `matlab_project` will be accessible for read/write at your ttyd session. Also change the UKB RAP folder to 'scripts' and download all scripts via 'dx' commands.
```
mkdir -p /root/matlab_project
chmod 777 /root/matlab_project

cd /root/matlab_project/

mkdir toolbox
cd toolbox
git clone https://github.com/fahsuanlin/fhlin_toolbox.git


dx cd scripts
dx download '*'

```


<details>
<summary> start docker image </summary>
- start docker image 

```
docker stop matlab-server 2>/dev/null && docker rm matlab-server 2>/dev/null

docker run --rm -it \
  --name matlab-server \
  --gpus all \
  --shm-size=40gb \
  -v /root/matlab_project:/mnt/matlab_project \
  -v /mnt/project:/mnt/project \
  --user root\
  myuser/matlab-fsl:fhlin_freesufer_fsl \
  bash
```
</details>



Start the docker image in tcsh with libraries needed for afni and vi:

```
docker run --rm -it   --name matlab-server   --gpus all   --shm-size=40gb   -v /root/matlab_project:/mnt/matlab_project   -v /mnt/project:/mnt/project  --user root  myuser/matlab-fsl-full:20250705 tcsh

docker run --rm -it   --name matlab-server   --gpus all   --shm-size=40gb   -v /root/matlab_project:/mnt/matlab_project   -v /mnt/project:/mnt/project  --user root  myorg/my-fsl:latest tcsh
```

All files created/edited at /mnt/project will be at /root/matlab_project. 

**Tips**: test the existence of libraries for afni:

```
ldconfig -p | grep libXp
ldconfig -p | grep libpng12
```
Results should not be empty if libraries are properly installed.

- Start matlab inside the docker image

```
#install fsl??
#wget https://fsl.fmrib.ox.ac.uk/fsldownloads/fslinstaller.py
#python3 fslinstaller.py --dest /usr/local/fsl


#freesurfer setup
cp /mnt/project/scripts/fs_license.txt /usr/local/freesurfer/.license

setenv FSL_DIR /usr/local/fsl
source $FSL_DIR/etc/fslconf/fsl.csh
setenv FREESURFER_HOME /usr/local/freesurfer
source $FREESURFER_HOME/SetUpFreeSurfer.csh

setenv LD_LIBRARY_PATH /usr/lcoal/fsl/lib/:$LD_LIBRARY_PATH


#install python2 (for freesurfer)
sudo apt-get update
sudo apt-get install -y python2-minimal

rm /usr/local/fsl/bin/python
ln -s /usr/bin/python2 /usr/local/fsl/bin/python


cd /mnt/matlab_project

matlab -nodesktop -nosplash
```

