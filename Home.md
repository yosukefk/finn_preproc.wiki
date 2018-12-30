Welcome to the finn_preproc wiki!

I am dumping here whatever note for using docker.

## docker run and docker exec

### docker concepts

Better spend half an hour or so to familiarize yourself with docker design.  I suggest getting started page of docker website.  Here is what I think bare minimum things you need to know.

* docker image

You either download or build into your local machine (for finn preprocessor, you build this by `docker build`).  This becomes template for docker container.  In finn preprocessor, this has instruction to get environment right (written in Dockerfile) and code for processing (mostly in code_anaconda).  No data or database is included.

* docker container

**[TODO]** 

* run, start, stop

run to create container, you can start/stop.  **[TODO]** 

* Kitematic GUI tool

Nice **[TODO]** 

### -v (--volume) option

-v option allows docker to use a directory in host machine as if it was part of docker container.  This I found tricky to get it right, at least on Windows.  

If you are using "docker toolbox" (meant for older OS), 

## Interactive use

### run arbitrary system command

From jupyter notebook, run by `!echo hello` to run system command echo with argument hello.

### bash (Interactive use)

If you need to have command prompt (for debugging etc) and one line !cmd from jupyter is not enough, do follows. 

`docker -it -e DEBIAN_FRONTEND=dialog finn /bin/bash`

DEBIAN_FRONTEND=dialog allows you to make the shell to respond to control character as expected (e.g. ctrl-Z to suspend)

### psql

you could install postgreSQL in host computer, and run psql with appropriate host (either localhost, or docker assigned machine ip) and port (5432).  username is docker, password in docker.  database is either gis or finn (**[TODO]** be sure)

Alternatively, start bash and then use psql in the docker container

### QGIS

To visualize content of PostGIS, it is highly recommended to install QGIS on host computer.  You can get it from [QGIS website](https://qgis.org/).  I found [Alex Urquhart's blog](https://alexurquhart.com/post/set-up-postgis-with-docker/) very easy to follow.  There is also [README from kartoza/postgis](https://hub.docker.com/r/kartoza/postgis/), on which the finn preprocessor docker is developed.