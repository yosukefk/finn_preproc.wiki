# Docker Toolbox for Windows

## Installation

### 1. Install Docker Toolbox

Make sure that you select "Git for Windows" to be installed as well, unless you have other plan for downloading finn code.

<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_toolbox/toolbox2.png" width="640">

After installation, you click on "Docker Quickstart Terminal" icon from Start menu (or use Windows Search tool to find the Quick start terminal.

<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_toolbox/toolbox3.png" >

It will bring up a terminal, and starts initial setting up.

<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_toolbox/toolbox4.png" width="640">

At the end the terminal should refresh to image like below.  This process takes probably like 5 min.  

<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_toolbox/toolbox5.png" width="640">

While "waiting for ip" message is shown above, things are going on in "Oracle VM" starting up.  I noticed that Docker Toolbox occasionally fail to get notification from Oracle VM that things are ready, and it waits forever.  So if you wait 10 min and doesn't seems like anything is happening (or get some error message seen below), you close the Docker Quickstart terminal and open again.  OFten time you see the whale print in terminal.

### 2. Configure Oracle VM Virtual Machine

You have to modify two things in virtual machine.  Easiest way for this is to use `docker-machine` command line program.  You start Windows `Powershell`.

<img src="https://raw.githubusercontent.com/yosukefk/finn_preproc/master/images/demo_desktop/ps1.png" width="320"> <br />
<img src="https://raw.githubusercontent.com/yosukefk/finn_preproc/master/images/demo_desktop/ps2.png" width="640">

Docker creates a virtual machine named "default" by default.  You may already have such machine.  The default machine has only 20GB of storage allocated, which may be too small for application you are going perform.  You can check if such machine exists, with `docker-machine ls`

<img src="https://raw.githubusercontent.com/yosukefk/finn_preproc/master/images/demo_desktop/dm1.png" width="640">


If the machine exists, we will delete this machine first.  To do that, you have to **close the Docker Quickstart Terminal if it's open**  (or be prepared to log out and log back in to machine).  Now you issue command `docker-machine rm default`.  This will get rid of the default machine.

<img src="https://raw.githubusercontent.com/yosukefk/finn_preproc/master/images/demo_desktop/dm3.png" width="640">

With this command you should see empty line with `docker ls`

ℹ️ you can, and may want to use different machine for different finn run, but for simplicity we assume you want to use only one machine.

ℹ️ This URL for detail of oracle VM use for docker.  https://docs.docker.com/machine/drivers/virtualbox/


#### 2.1 Storage

Now you create new virtual machine "default" with larger virtual storage size specified.  To do that, use command `docker-machine create --virtualbox-disk-size="200000" default`.  This will reseves 200GB of storage size as virtual disk.  Before running this command, read next section first.


#### 2.2 Shared Folders

FINN relies on share folder feature of docker.  Files you have in your local disk can be access from finn preprocessor in docker.  By default docker toolbox for windows sets "C:\Users" as share folder.  If you intend to download/use finn preprocessor codes/files somewhere and "C:\Users" no extra option is needed.  

If you want to use other folder's you need to specify the folder.   For example if you want to use somewhere under "D:\Data2" on your machine, you use `--virtualbox-share-folder="\\?\D:\Data2:d/Data2"`.  Make sure that you match the formatting (use of slash, etc) matches as example:  You first have "\\?\", then the Windows folder "D:\Data2", followed by a colon ":", then again the folder name but start drive letter in lower case, omit : from path, replace "\" with "/".

Your command for docker-machine will be like below.
 `docker-machine create -d virtualbox --virtualbox-disk-size="200000" --virtualbox-share-folder="\\?\D:\Data2:d/Data2"   default`

<img src="https://raw.githubusercontent.com/yosukefk/finn_preproc/master/images/demo_desktop/dm4.png" width="640">


This takes five minutes or so, particularly slow when "waiting for an IP..." message are shown.  Eventually you will see the message below.

If you screwed up, you stop the machine `docker-machine stop default`, then remove the virtual machine `docker-machine rm default` then start over.


#### 2.3 Memory and CPU (Optional)

You may also want to change the upper bound of CPU and Memory use.  Note that this can be done very easily after you accumulated your work on finn processing, without losing them.  So you can do it later too.

First you have to stop the virtual machine (and all the containers if it was running).

```
docker stop finn
docker-machine stop default
```
Although customization so far was done when docker machine (virtual machine) is created, I explain how to modify existing virtual machine, and for that, GUI tool would be easier.  We use "Oracle VM Virtualbox" tool.

<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_toolbox/vm0.png" width=320px>

It should bring up an window like below with only one virtual machine "default" which you created.  This is the Linux virtual machine running on Windows, and Docker will run inside of this vitual machine.  The image below says "running" but in your case it should say "Power off", since you `docker-machine stop default`.  if not, do it again from `powershell`, it should stop.

<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_toolbox/vm1.png" width=640px>



Now start `Settings` dialog for the machine.

<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_toolbox/vm3.png" width=640px>

It will show dialog below.

<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_toolbox/vm4.png" width=640px>


Click on `System` from from side bar, and choose `Motherboard` tab.  Increase the allocated memory to something larger.  In my case the Windows machine has 64GB, and Oracle VM reserved only 1GB.  I made it to 32GB, and you can probably go futher (i guess the green shaded part is recommended range?)

<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_toolbox/vm9.png" width=640px>

Similarly, increase the CPU allocation from `Processor` tab.  I made it from default 1CPU to 4CPU, out of total 8CPU cores that machine has.

<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_toolbox/vm10.png" width=640px>


ℹ️ During the course of setting up, docker may stop functioning as expected:  For example, a virtual machine that was working earlier stopped working when different virtual machine was managed.  I found that rebooting machine is sometime needed to reset the glitch.  Stopping the docker machine, or logging out from your Windows session is sometime not enough, probably because some of process by oracle VM is ran by administrator priviledge and improper function of such process causes problem with docker.  Our experience is that once we set up virtual machine, and then docker container is build, they typically behave as expected.   That's said, it would be probably good idea to use "Docker Desktop" if possible, since Docker Toolbox is a legacy product and user community is expected to shrink in future.


## Daily Use


**[TODO]** Rewrite this section assuming that user mainly follows main README.md, that means uses powershell.
* the fileter command for interpret the path is going to be `filter docker-path { '/' + $_.tostring().substring(0,1).tolower() + $_.tostring().substr
ing(1) -replace '\\', '/' -replace ':', ''}` .   Ridiculously long..   Or shall I recommend using Quickterminal which has bash...?
* I should mention docker-machine start (and docker-machine stop) at the begining of day.  
* Also URL for the notebook is different , mention `docker-machine ip`

### Start Docker

You start with `Docker Quickstart Terminal`.
<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_toolbox/demo0.png" width=200px>

It may look hung with text that reads:

> Starting "default"...  
> (default) Waiting for an IP...  

<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_toolbox/demo1.png" width=640px>

If you are lucky you will be greeted with message similar to following:

<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_toolbox/demo6.png" width=640px>

---

However, in my experience it often happens that Docker Qutickstart Terminal give it up after 5 min.  You will see message below

> Too many retries waiting for SSH to be available.  Last error: Maximum number of retries (60) exceeded  
> Looks like something went wrong in step ´Checking status on default´... Press any key to continue...  

<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_toolbox/demo2.png" width=640px>

But turned out that I don't have to panic.  At least on my machine, `Oracle VM`, the back end virtual machine for Docker Toolbox, often takes more than 5 min. to starts up.  

All you have to do is to wait another 5 min. or so, and start the Docker quickstart Terminal again.  You will get the greeting from the whale and you can start using docker commands.

---

When Docker is having trouble starting, you can open `Oracle VM VirtualBox`.  
<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_toolbox/demo10.png" width=200px>

You will see `default` virtual machine running, like below.  

<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_toolbox/demo3.png" width=640px>

You click on arrow icon `Show` in toolbar to see the state of the virtual machine.  It will bring up a terminal, and you may see something like below.  And it looks like doing nothing.  

<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_toolbox/demo4.png" width=640px>

But this is where things look unresponsive but something going on in the behind.  Docker tries to talked to virtual machine at this state and i guess it stays silent, making docker to give it up.  But eventually the virtual machine gets back to you with Linux command terminal like below.

<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_toolbox/demo5.png" width=640px>

If you start `Docker Quickstart Terminal` when virtual machine is at this state, you will be greeted with regular docker message with a whale.

:information_source: By the way, this Linux terminal is what Docker sees as a host.  It is a middle man between Windows10 and Docker.  Often times some description of docker's functions and behaviors refers to host machine.  In Docker Toolbox for Windows, this Oracle VM's virtual box serves as the host machine.  For example if you create named Volume with `docker volume create`, they are made within this virtual machine.

---

Another thing I noticed is that docker often fails to start when I started QGIS first, which try to access postgis in docker.   I realized that i forgot to start docker/finn, so i try to start the docker-machine.  But it is too late, something is fighting each other on network (TLS?) and docker-machine doesnt work correctly, so finn cannot be started.   

What I have to do is to log-off machine, start docker first (using `Docker Quickstart Terminal`), start finn (`docker start finn`).  Then open QGIS.  Hope that resolve the issue, if you have cold sweat realizing that docker doesn't start...

In Docker Desktop (newer implementation of Docker on Windows), default is to start docker when you login.  Maybe it's is good idea to set that way with docker toolbox too, since it wouldn't take up too much resources by itself.


### Stop Docker

You may run `docker-machine stop` to stop the Docker daemon.  You may want to stop the containers before do this.  These are clean way to shut things down.

<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_toolbox/demo8.png" width=640px>
