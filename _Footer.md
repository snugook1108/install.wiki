```
conda deactivate
export PETSC_DIR=$HOME/libs/petsc
```
```
cd moose
unset PETSC_DIR PETSC_ARCH
./scripts/update_and_rebuild_petsc.sh -prefix=$HOME/libs/petsc
```
