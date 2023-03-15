# How to build a rootfs via Docker
0. Make sure you have git and docker installed on your PC
1. git clone this repository, and cd into it
2. Open a terminal and run 
> ./build_via_docker

The build may take 10~20 minutes, depending on your network condition and machine capabilities. After the build is finished, run
> docker images

and you should see an image called ok8mp-ubuntu-builder

## Notes
1. Building the docker image may take a long time.
2. After cloning the openpilot project, a couple of submodules will be automatically downloaded by
> git submodule update --init

If you are in mainland China, make sure you have a VPN, otherwise the download process may not be stable.

# How to extract rootfs into a tarball
If you want to extract the rootfs into a tarball, simply run 
> ./build_via_docker xfs

Then you should see a filesystem.tar in the 'build' directory