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

Docker creates a virtual machine named "default" by default.  You may already have such machine.  The default machine has only 20GB of storage allocated, which may be too small for application you are going perform.  So we will delete this machine first.  To do that, you have to **close the Docker Quickstart Terminal if it's open**  (or be prepared to log out and log back in to machine).

Docker Toolbox used "Oracle VM" as underlying virtual machine.  Click on "Oracle VM" icon as seen below, or use Windows search bar to start it.

<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_toolbox/vm0.png" width="640">

You should see windows like below:

<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_toolbox/vm1.png" width="640">

The "default" icon in left side panel is the virtual machine created by docker.  Right click and choose "Settings..."

<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_toolbox/vm2.png" width="640">

#### 2.1 Storage

Finn tool uses PostGIS database to process data, and this database is stored inside the Linux virtual machine that Docker manages.  In the case of Docker Toolbox, this virtual machine is hostied by Oracle VM Virtual machine.  This virtual machine has an disk image to store data.  The default size is 20 GB.  It is too small for global application.   It is highly recommended to specify larger storage size before starting any work.  Theoretically you should be able to expand this storage size later, but it is a lot more husstle to actually do that (not just increase the size of storage, you have to keep the data intact.  Also you have to modify Linux configuration to use larger size).



#### 2.2 Shared Folders

## Daily Use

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

### Stop Docker

You may run `docker-machine stop` to stop the Docker daemon.  You may want to stop the containers before do this.  These are clean way to shut things down.

<img src="https://github.com/yosukefk/finn_preproc/blob/master/images/demo_toolbox/demo8.png" width=640px>

