# How to build a rootfs via Docker
## Warning: it is best advised that the build process run on an aarch64 machine (e.g. Apple M1 chip running Ubuntu on it). If you build this Docker image on a x86_64 machine, the image may not suit well to OK8MP-C dev board.
0. Make sure you have git and docker installed on your PC
1. git clone this repository, and cd into it
2. Open a terminal and run 
   > cd \<your local repository of openpilot-rootfs project\>  
     ./build_via_docker

   After the build is finished, run
   > docker images

   and you should see an image called **ok8mp-ubuntu-builder**

## Notes
1. Building the docker image may take as long as 10~20 minutes, depending on your network condition and machine capabilities.
2. After cloning the openpilot project, a couple of submodules will be automatically downloaded by
   > git submodule update --init

   If you are in mainland China, it is advised that you use a VPN to connect to the internet, otherwise the submodule update process may not be stable.

# How to extract rootfs into a tarball
To extract the rootfs into a tarball, simply run 
> ./build_via_docker xfs

The extraction may take a couple of seconds. After that you should see a **filesystem.tar** in the 'build' directory