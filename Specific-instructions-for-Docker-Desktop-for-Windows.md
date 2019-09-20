# Docker Desktop for Windows

## Installation, Step by step instruction

### 1. Install Docker CE

It is recommended to login as an Administrator to install Docker.

Accepting default setting in installer is all you needed.  Eventually you will see following dialog:

<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_desktop/dockerDT2.png" width="640">

Docker will starts by itself after installation.  You will be prompted with following message.  Reply OK.

<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_desktop/First start as admin.png"  width="640">

Machine reboots, and docker auto-starts.  You will see following message:

<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_desktop/after reboot.png"  width="320">

### 2. Add yourself to `docker-users` group

You may need to add yourself as an user group `docker-user`.  If you don't you will met with following error when you try to use Docker as regular user:

<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_desktop/dockerDT3.png">

To fix this problem, you have to log in as Administrator, and start `Computer Management` tool.

<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_desktop/add user1.png"  width="320">

Navigate to `Computer Management (Local)`, `System Tools`, `Local Users and Groups`, `Groups`, `docker-users`

<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_desktop/add user4.png"  width="640">

Right click and open `Properties`.

<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_desktop/add user5.png"  width="320">

It allows you to add your regular account.

<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_desktop/add user6.png"  width="320">

Now you should able to run FINN as yourself (regular user)

### 3. Customize Docker Settings

Need to modify two settings of Docker Desktop for Windows.  You access the Docker settings from Docker tray icon, on your bottom right of screen:

<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_desktop/dockerDT4.png"   width="320">

You will see dialog like this:

<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_desktop/dockerDT5.png"   width="640">

#### 3.1 Shared Drive

First, we have to allow access C: drive, or whatever drive you downloaded FINN code, and run the code.  Click on `Shared Drive` on the right, to see page like below.

<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_desktop/dockerDT6.png"   width="640">

Share the drive where you run FINN.   If you are using drive other than C: to download finn and plan to use that drive for your work, enable the drive you chose.

<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_desktop/dockerDT7.png"   width="640">

#### 3.2 Storage Size (of virtual machine)

Next, you may want to make the Make Max storage larger.  The default 64GB.  This certainly fits the small testOTS_092018 case.  It may fits annual, global run for one year (need to check).  Also, this can be expanded without loosing your work after you starting running FINN (I confirmed this).

The storage we configure here is where the virtual machine is stored, which holds the PostGIS database, independent of where you download finn tool and other data you will generate.  

<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_desktop/dockerDT8.png"   width="640">

### 3.3 Storage location

As you see in the screenshot above, default location of the "storage" is on System drive, such as "C:\\Users\\Public\\Documents\\Hyper-V\\Virtual hard disks\\DockerDesktop.vhdx".  You may want to use another drive, different from the drive for Windows, such as a directory "D:\\finn\\docker".  The computer itself becomes more stable if docker fill the disk.   

To do that, (1) make sure that no container is running (if they do use "docker stop XXX" command to stop them), (2) click the "Browse" button next to the "Disk image location" box. (3) Small dialog pops up to choose directory (see screenshot below).  Point to the directory you want to store stuff (e.g. "C:\\finn\\docker" ). Press "OK" (4) Back to the Advanced Setting dialog, Click "Apply" button at the bottom of the dialog.  Docker says that it is restarting, and in a minutes or two, docker is ready to use.

<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_desktop/dockerDT10.png">

### 3.4 Changes can be done later

I am fairly confident that you can make changes in this Section 3, after you have started using finn preprocessor.  Your work in the database (e.g. imported raster) will be retained after the changes here.  

### 4. docker build

Docker "image" needs to be built.  For Docker Desktop, `Powershell` is recommended.

<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_desktop/ps1.png"   width="320">  <br />
<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_desktop/ps2.png"   width="640">

Acquire this repository with `git clone`.

<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_desktop/ps3.png"   width="640">

Then with `docker built` command, docker "image" is created.

<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_desktop/ps4.png"   width="640">  <br />
<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_desktop/ps5.png"   width="640">

Image is built now.  You can confirm by `docker image ls`

<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_desktop/ps7.png"   width="640">

### 5. docker run

First create "named volume"
<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_desktop/ps6.png"   width="640">


**[TODO]**  continue adding more screenshots


### 6. docker exec

### 7. Jupytor Notebook

### 8. docker stop/start

## Miscellaneous issues.

### docker run

I met with this error one time:

C:\Program Files\Docker\Docker\Resources\bin\docker.exe: Error response from daemon: driver failed programming external connectivity on endpoint finn (ca220ae216b0d280958d41c2bba68ae8c8122584beb72753217de93e81fe15c1): Error starting userland proxy: mkdir /port/tcp:0.0.0.0:8888:tcp:172.17.0.2:8888: input/output error.

Don't despair, there is a [fix](https://github.com/docker/for-win/issues/2722).

### Start/stop troubles

**TODO** it can screw up when i change password for the machine.  Anything else worthy of mentioning here?

### Hack Hyper-V

Configuring Hyper-V can be done indircectly from docker desktop configuration, as explained in Section 3.

In case you need to dig into the Linux virtual machine, this page explains how:  

https://www.bretfisher.com/getting-a-shell-in-the-docker-for-windows-vm/  
https://github.com/justincormack/nsenter1  

Specifically, 

```
docker run -it --rm --privileged --pid=host justincormack/nsenter1
```