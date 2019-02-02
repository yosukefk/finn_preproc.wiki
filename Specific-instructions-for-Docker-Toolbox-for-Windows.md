# Docker Toolbox for Windows

## Installation

### Configure Oracle VM

**TODO** I will put specific information of setting virtual storage size, change the size (hopefully i can), number of CPUs here.  This information is relevant only when you use Docker Toolbox for Windows.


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

