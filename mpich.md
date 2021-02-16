```shell
export PATH=/home/1ox/gcc-8.3.0/bin:$PATH
export LD_LIBRARY_PATH=/home/1ox/gcc-8.3.0/lib64:/home/1ox/gcc-8.3.0/lib:/home/1ox/gcc-8.3.0/lib/gcc/x86_64-pc-linux-gnu/8.3.0:/home/1ox/gcc-8.3.0/libexec/gcc/x86_64-pc-linux-gnu/8.3.0:$LD_LIBRARY_PATH
```
```shell
../configure --prefix=$HOME/mpich-3.3-install \
--enable-shared \
--enable-sharedlibs=gcc \
--enable-fast=O2 \
--enable-debuginfo \
--enable-totalview \
--enable-two-level-namespace \
CC=gcc \
CXX=g++ \
FC=gfortran \
F77=gfortran \
F90='' \
CFLAGS='' \
CXXFLAGS='' \
FFLAGS='' \
FCFLAGS='' \
F90FLAGS='' \
F77FLAGS=''
```
```shell

export PATH=/home/1ox/mpich-3.3-install/bin:$PATH
export C_INCLUDE_PATH=/home/1ox/mpich-3.3-install/include:$C_INCLUDE_PATH
export CPLUS_INCLUDE_PATH=/home/1ox/mpich-3.3-install/include:$CPLUS_INCLUDE_PATH
export FPATH=/home/1ox/mpich-3.3-install/include:$FPATH
export MANPATH=/home/1ox/mpich-3.3-install/share/man:$MANPATH
export LD_LIBRARY_PATH=/home/1ox/mpich-3.3-install/lib:$LD_LIBRARY_PATH
```