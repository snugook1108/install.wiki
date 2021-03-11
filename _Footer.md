```
export PETSC_DIR=$HOME/libs/petsc
export PETSC_ARCH=arch-moose
export LIBMESH_DIR=$HOME/libs/libmesh
```
```
cd moose
unset PETSC_DIR PETSC_ARCH
./scripts/update_and_rebuild_petsc.sh -prefix=$HOME/libs/petsc
./scripts/update_and_rebuild_libmesh.sh -prefix=$HOME/libs/libmesh
```
