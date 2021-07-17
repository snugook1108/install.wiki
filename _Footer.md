sudo service ssh --full-restart
```
git clone https://github.com/idaholab/moose.git
cd moose
git checkout master
git fetch upstream
git pull
git submodule update --init
git submodule foreach --recursive 
./scripts/update_and_rebuild_libmesh.sh 
```
