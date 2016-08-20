### Install

Since Windows is not recommended and installation instructions for Unices are system-specific I won't cover anything here. Use Google and common sense.

### Images

Docker revolves around images and containers. Image is a recipe according to which instances (containers) are created. Images themselves are built according to instructions in files called "Dockerfile". Images are arranged in layers: at the time of writing we use debian image as our base, which is used by audiopyle-base-image to throw in some basic setup. Using this base image we build another layer and so on.

To build an image using Dockerfile in your current directory use command
`docker build -t image-name-in-case-of-success .`.
In case of failure image will be untagged (will list as \<none\>). To list images use command `docker images`.

There are few ways to run containers.
`docker run image-name command-to-run` will create a container and execute command inside it. Add `--name="some-name"` to name the container. You can run container interactively by adding `-it`. Container will stop after issued command finishes.

To create container but not run it use `docker create image-name command-to-run`. It accepts all of the arguments I mentioned in previous paragraph. You can then issue `docker start` to start container (add `-i` to run interactively). Also see `docker attach` in your system manual.

To list running containers run `docker ps`; to include those stopped add `-a`.
 
Over time images that failed to build and unused containers will consume your disk space. The command to remove container is `docker rm container-name`, to remove image use `docker rmi image-name`. However removing everything manually can be painfull.  
`docker rm $(docker ps -a -q)` will take care of containers. To erase untagged images use  
`docker rmi $(docker images | grep "^<none>" | awk "{print $3}")`.
These commands work in bash, and may or may not work in different shell.

Commands useful for debugging locally: `docker inspect container-name` will yield information about given container and `docker logs container-name` which is pretty self-explanatory.