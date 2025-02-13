# Compute cluster info

This page is a list of notes about how the machines we have available are set up, with the idea that at some point some or all of this will be automated. If you do any admin on any of the machines, please try keep this page up to date.

We currently have two generally accessible machines, `sherwood` and `kinabalu` - both have similar specs, but kinabalu also has a GPU. We also have a number of other machines that we can provide access to for specific projects/deadlines on a case by case basis. 

If you want access to our machines, please get in touch with mwd24@cam… with description of why/who can vouch for you (e.g., your supervisor), your CRSid, and an ssh public key, and a note of any packages not already added that you need.

## OS Version:

- Ubuntu 22.04 LTS

## User setup

Users added via:

```bash
useradd -d /home/[csrid] -s /bin/bash -m [csrid]
usermod -a -G maps-priv [csrid]
chmod 755 /home/[csrid]
```

## Packages added:

Repositories added to apt:

- [download.docker.com](http://download.docker.com/) 
- [https://docs.docker.com/engine/install/ubuntu/](https://docs.docker.com/engine/install/ubuntu/)
- [https://cloud.r-project.org/bin/linux/ubuntu](https://cran.r-project.org/bin/linux/ubuntu/fullREADME.html#installing-r)
- [cloud.google.com](https://cloud.google.com/sdk/docs/install#deb)

Packages added via apt (and who requested them first)

- [containerd.io](http://containerd.io/)
- cmake
- docker-ce
- docker-ce-cli 
- docker-compose-plugin
- duf
- fish
- gdb
- git
- git-lfs
- google-cloud-cli
- golang-1.18 
- grass
- ipmitool
- libarchive-dev
- libgdal-dev
- ibgmp3-dev
- libgtk-3-0
- libfontconfig1-dev 
- libfribidi-dev
- libharfbuzz-dev
- libjq-dev
- libmpfr-dev
- librdf0
- libsecret-1-dev
- libsodium-dev 
- libudunits2-dev
- jq 
- mosh
- openJDK 
- parallel
- postgis 
- python3-pip
- qgis
- r-base
- tmpreaper
- tree
- unrar
- unzip 
- x11-apps
- xdu
- zsh 

Packages added system wide via pip:

- virtualenv 

Packages added manually from source:

- https://github.com/OSGeo/GDAL
- https://github.com/carboncredits/littlejohn

Packages added manually from deb:

- https://github.com/ClementTsang/bottom

## Hardware:

- AMD EPYC 7702 64-Core Processor
- 1 TB RAM
- [https://www.gigabyte.com/Enterprise/Rack-Server/R182-Z91-rev-100](https://www.gigabyte.com/Enterprise/Rack-Server/R182-Z91-rev-100)

## Storage:

- / - includes /home, just 100GB, so please limit your usage to 5GB or so
- /scratch - local storage for work in progress, 15TB
- /maps - networked storage for primary data (GEDI, JRC, etc), 150TB

When working please put your geospatial data for your project on /scratch whilst working, and on /maps for any primary source data or final published results.

## Docker usage:

Docker is installed, but not expected to be run as root for security reasons, instead it is setup to run as the user who needs to run it (aka, it is setup rootless [[as per these instructions](https://docs.docker.com/engine/security/rootless/)](https://docs.docker.com/engine/security/rootless/)). This means that you need to run a couple of steps before you can use Docker:

- There is a one-time setup command you must run:

```bash
 $ /usr/bin/dockerd-rootless-setuptool.sh install
```

- Once this has run, it will tell you to set a couple of environment variables (as example below). Please add these to your .bashrc (or whatever shell you use regular). It is important that you don’t copy the below, as the user ID number is custom to you!

```bash
...
[INFO] Creating CLI context "rootless"
Successfully created context "rootless"

[INFO] Make sure the following environment variables are set (or add them to ~/.bashrc):

export PATH=/usr/bin:$PATH
export DOCKER_HOST=unix:///run/user/10xx/docker.sock
```

- Each time you want to use docker you’ll need to run this command (technically you only need to do this if sherwood has been restarted, but there’s not downside to running it each time):

```bash
$ systemctl --user start docker.service
```

- Now you should be able to run docker images as usual:

```bash
$ docker run hello-world
```

## Miniconda

Miniconda is used by several people in the group, which is great, but by default it'll install a lot of things in your home directory, which is less good. If you install miniconda please do so using /maps/[username]/miniconda3 rather than /home/[username]/miniconda3. This has the advantage that as we add more machines other than sherwood, you'll be able to access your conda environments from the other machines just by copying your .bashrc across.