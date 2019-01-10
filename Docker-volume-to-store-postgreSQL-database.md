You may want/need to know where the data located.

# Docker's data storage

Finn preprocessor uses three different way to store data around a docker container.  They are explained in full in Docker's [documentation for storage](https://docs.docker.com/storage/).  Brief description below for the ones we are using 

1. Container's writable "layer"  
`docker run` creates a container from image, and you do analysis in there.  But what you do in container, e.g., imported data into storage, will disappear when you delete the container.  This probably is not a very good place to store PostGIS database.

2. "Bind mount"
Bind mounted storage allows docker container to access part of host machines file system.  Finn preprocessor uses this mechanism to provide code:  We are using option `-v $(pwd):/home/finn`, so that from the container, what you have in local filesystem is readable/writable.  Finn preprocessor reads/executes python script etc stored there, read the data from there, and write intermediate/final output to there.

3. "Volume"
The above works well, but it may cause trouble if host machine is Windows.  Finn preprocessor uses PostGIS in the docker container which is a Linux binary.  So it tries to do things in Linux way and some of them doesnt work as expected if the host machine is not Linux.  Volume is a virtual file system managed by docker, so from PostGIS it function as if a Linux file system and it functions as expected.  We are doing `docker volume create pg_data` before we run a container, and then use `-v pg_data:/var/lib/postgresql` when running container.  First command creates a virtual file system to be mounted in to docker (it is physically located on host machine, i explain that below), and `-v` option for `docker run` ties the container to the storage.

Note that both bind mount and volume uses `-v` (or `--volume`) flag.  They differ only by the use of absolute path on the system ( $(pwd) in our example), or a volume name (pg_dat## a in our example).  

# Specific suggestions for different type of docker environment

## Docker Toolbox on Windows

"Docker Toolbox" is an older implementation of docker for Windows, and older version of Windows are stuck with this version.  It differs from Docker Desktop that it runs on top of Oracle VM.  Oracle VM creates virtual Linux machine, and docker runs on top of. 

### bind mount

Oracle VM by default allow the machine to access things in C:\Users.  If you want to have finn preprocessor (code and data) to be located in other directory, drive, you have to modify Oracle VM.  [This answer in stackoverflow](https://stackoverflow.com/questions/33126271/how-to-use-volume-option-with-docker-toolbox-on-windows/42435077#42435077) explains how.

`-v $(pwd):/home/finn` may or may not work.  Alternative method you may try (may work on cmd terminal, the classical command prompt) is `%cd%` instead of `$(pwd)`.  `-v "${pwd}:/home/finn"` may work on Windows powershell, note the double quote around it.  If none works, the method that's going to absolutely work is to spell out the location where you have 

### named volume

I will study more, but I think this will be inside oracle virtual machine.  If I say nothing, it will be 19GB storage.  I hit problem hard and disk got full and couldn't rescue my posgis database.  I wasn't using named volume, just play container's writable layer.  But I believe it is going to be same, as the pg_data name space is located in side a file C:\Users\yosuke\.docker\machine\machines\default\disk.vmdk (7zip can open this file somehow)

I will test if this named volume expand as needed, and if not I will create machine with giant storage.

Will read [this stackoverflow question](https://stackoverflow.com/questions/33933107/change-docker-machine-location-windows)

### Oracle VM

I haven't done systematic test, but it is very likely that both of bind mounts and named volumes is subject to the size of docker-machine's storage.  By default, I am getting ~20GB size for the virtual disk mounted as / in docker container.  To increase this, you have to create docker machine.  In my case, I want to use D: drive (it will default to C:\User\_username_\.docker ).  What I guess makes the most sense is to follow these steps:

1. Change User's environment value as follows:  
<pre>
MACHINE_STORAGE_PATH    D:\Data\.docker
DOCKER_CERT_PATH        D:\Data\.docker\machine\machines\default
</pre>
You use Windows control panel, system advanced setting something like that...  Top one is new variable, and second one was pre-existing variable that i needed to edit.

2. Create new default machine, in Windows powershell  
`docker-machine create -d virtualbox --virtualbox-storage-size "200000"`  
The above makes 200GB virtual disk.  My understanding is that it will grow in the size as needed, until it hits this quota.  You may have to first `docker-machine ls` to see if you have default already, and `docker-machine rm default`. 

Unfortunately, i even don't bother keeping what's in pre-existing docker-machine.  My experience is sometime just wipe old one and create new machine is shaky (sometime stops in the middle and i don't understand why it fails one time and success in other time).   I agree that it takes time to data in/out of database, but i'd guess it is more hustle to salvage this virutal drive.  It's is better to (1) keep the original data safe (2) use pg_dump to make backup of database from time time and restore from it after each catastrophe.

Good luck...

## Docker Desktop on Windows

I had high hope for this new implementation, since it is seems to use Windows' disk space more seamlessly from docker container.  I seems to have success creating docker database with bind mounted Windows disk space.  But as of late 2018, there seems to be many blog posts that this new implementation is not as reliable as docker toolbox.  In fact I tried today (2019-01-02) but somehow Docker itself fails to start up with "Hyper-V encountered an error trying to access an object on computer 'XXXXX' because the object was not found. The object might have been deleted. Verify that the Virtual Machine Management service on the computer is running."[this docker/for-win issue](https://github.com/docker/for-win/issues/2110).  It may be related that I needed to reset password, but i had many attempts of wipe everything out and reinstall Docker from scratch and still cannot let it to work.   So I am a bit pessimistic on this application.

At the end, it probably was problem of docker side for my case.  I *think* it remembers the older Windows domain password.  I clicked "Restore default setting" for the Storage tab, and it asked me password for the machine and it got back to normal.  There are many pit holes in different places and the error message is not descriptive at all.  So it was hard for me to figure out what went wrong.  Anyways,

### bind mount

By default C: drive is accessible from Docker.  But I may have to go to Docker's "Setting", "Shared Drive" and turn off and on manually.  It will ask you Windows domain password.  

As was for Docker Toolbox, the bind mounted disk cannot used by PostGIS.

### named volume

I am now using named volume for database. Without doing too much customization, it looks like virtual hard drive is created using  "C:\Users\Public\Documents\Hyper-V\Virtual Hard Disks\MobyLinuxVM.vhdx", with 59.6GB upper bound.  So probably this need to be customized to have larger storage.



### Hyper-V

With Docker Desktop uses Microsoft Hyper-V as backend.  Windows has "Hyper-V Manager", and that would let you customize the virtual machine where the storage for the virtual machine is, how many cpus.  I am running with default.  Will figure out how to make the storage bigger etc.

Alternative approach would be to use PostGIS's feature to keep raster data outside of database.  In that way, i can keep many tif files on Windows HDD, bind mounted to docker, then PostGIS in docker is going to use them as needed.  Size of database won't be that large, just the polygons for the fire.  This approach applies to Docker Toolbox too.

## Docker on Mac

It may have similar issue as Windows version.  Kartoza/postgis has this [issue 31 Directory sharing](https://github.com/kartoza/docker-postgis/issues/31) using Mac.

## Docker on Linux

Will look for an appropriate machine to test Linux.