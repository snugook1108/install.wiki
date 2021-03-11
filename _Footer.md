```
export PETSC_DIR=$HOME/libs/petsc
export PETSC_ARCH=arch-moose
export LIBMESH_DIR=$HOME/libs/libmesh
```
```
git clone https://github.com/idaholab/moose.git
cd moose
git checkout master
git fetch upstream
git pull
git submodule update --init
git submodule foreach --recursive 
unset PETSC_DIR PETSC_ARCH
./scripts/update_and_rebuild_petsc.sh -prefix=$HOME/libs/petsc
./scripts/update_and_rebuild_libmesh.sh -prefix=$HOME/libs/libmesh
```
