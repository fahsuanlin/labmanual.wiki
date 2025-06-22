## Login

Start a ttyd session

```
dx login

dx run ttyd --instance-type mem2_ssd1_gpu_x16
```

## Matlab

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

### Save docker container

- find active docker image

```
docker ps -a
```


```
docker commit 87eeb3aa26ba mathworks/matlab-deep-learning:fhlin
```

## FreeSurfer installation

### Create a Dockerfile to install FreseSurfer

- Write a file `Dockerfile` at /root with the following content.

```

FROM mathworks/matlab-deep-learning:fhlin

USER root
RUN apt-get update && apt-get install -y \
      tcsh bc libgl1-mesa-glx libglu1-mesa libxmu6 libxi6 libxt6 libxrender1 zlib1g curl && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /usr/local
# Use the correct FTP URL and exact filename for FreeSurfer 7.3.2:
RUN curl -L -o freesurfer-7.3.2.tar.gz \
     ftp://surfer.nmr.mgh.harvard.edu/pub/dist/freesurfer/7.3.2/freesurfer-Linux-centos7_x86_64-stable-pub-v7.3.2.tar.gz && \
    tar -xzvf freesurfer-7.3.2.tar.gz && \
    mv freesurfer-7.3.2 freesurfer && \
    rm freesurfer-7.3.2.tar.gz

# Configure environment so every shell (and MATLAB) sees FreeSurfer:
RUN echo "export FREESURFER_HOME=/usr/local/freesurfer" >> /etc/bash.bashrc && \
    echo "source \$FREESURFER_HOME/SetUpFreeSurfer.sh"   >> /etc/bash.bashrc && \
    echo "export PATH=\$FREESURFER_HOME/bin:\$PATH"     >> /etc/bash.bashrc

USER matlab

```

- Install FreeSurfer

```
docker build -t mathworks/matlab-deep-learning:fhlin-freesurfer .
```

- Update the docker container with FreeSurfer

```
docker ps -a

docker commit 87eeb3aa26ba mathworks/matlab-deep-learning:fhlin_freesufer

docker save mathworks/matlab-deep-learning:fhlin_freesurfer | gzip > /root/matlab_fhlin_freesurfer.tar.gz
```

- Save the updated docker container in the project for future use.
```
dx upload matlab_fhlin_freesurfer.tar.gz
```

- Save a copy of `Dockerfile` file to project
```
dx upload DockerFile
```
Now `Dockerfile` should be at the project root.







## Run with data and FreeSurfer

Pull docker container from cloud.

```
docker load < /mnt/project/matlab_fhlin_freesurfer.tar.gz
```

Run the docker with data access.
```
docker run --gpus all -it \
  -p 8080:6080 \
  --shm-size=40gb \
  -v /mnt/project:/mnt/project:ro \
  mathworks/matlab-deep-learning:fhlin_freesurfer \
  -vnc
```

```
docker run --gpus all -it \
  -p 8080:6080 \
  --shm-size=40gb \
  -v /project:/mnt/project \
  mathworks/matlab-deep-learning:fhlin_freesurfer \
  -vnc
```

