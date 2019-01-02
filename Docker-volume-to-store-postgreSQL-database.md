You may want/need to know where the data located.

# Docker's data storage

Finn preprocessor uses three different way to store data around a docker container.  They are explained in full in Docker's [documentation for storage](https://docs.docker.com/storage/).  Brief description below for the ones we are using 

1. Container's writable "layer"  
`docker run` creates a container from image, and you do analysis in there.  But what you do in container, e.g., imported data into storage, will disappear when you delete the container.  So this is not very good place to store PostGIS database.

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

## Docker Desktop on Windows

Will go through the exercise with my newer laptop

## Docker on Linux

Will look for an appropriate machine to test Linux.