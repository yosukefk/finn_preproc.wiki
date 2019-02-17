# Specific instructions for Docker CE for Ubuntu

## Install docker

Follow instruction here

https://docs.docker.com/install/linux/docker-ce/ubuntu/

## Add docker user

You probably need to add yourself as docker user.

https://docs.docker.com/install/linux/linux-postinstall/#manage-docker-as-a-non-root-user

## Install QGIS

Instruction here.

https://www.qgis.org/en/site/forusers/alldownloads.html#debian-ubuntu

Specifically,

1. Edit `/etc/apt/sources.list` to add following two lines  

> deb     https://qgis.org/ubuntu bionic main  
> deb-src https://qgis.org/ubuntu bionic main  

`bionic` may need to be changed depending on specific version of ubuntu

2. Have to issue following command to let your machine know that the server is legitimate:  

```
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-key CAEB3DC3BDF7FB45
```

3. Ready to acutally install qgis  

```
sudo apt-get update
sudo apt-get install qgis python-qgis qgis-plugin-grass
```