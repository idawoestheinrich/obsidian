log into lxplus an run in terminal
```bash
export PATH="/afs/cern.ch/work/i/idwoesth/.pixi/bin:$PATH"
export PIXI_HOME=/afs/cern.ch/work/i/idwoesth/.pixi
export PIXI_CACHE_DIR=/afs/cern.ch/work/i/idwoesth/.cache
```
go into the aegir file and run 
```
export PATH=/cvmfs/ship-nightlies.cern.ch/pixi/0.72.0-rattlerfs-layers-d5a7568/bin:$PATH
cd /path/to/FairShip
pixi cvmfs build    # build (once, and again after code changes)
pixi cvmfs          # enter the environment
```


New connection: 
```
git clone https://github.com/ShipSoft/aegir.git
cd aegir
pixi run build
pixi run phlex -c workflows/pythia8_mt.jsonnet
```

or 

```
git clone https://github.com/ShipSoft/aegir.git
cd aegir
export PATH=/cvmfs/ship-nightlies.cern.ch/pixi/0.72.0-rattlerfs-layers-d5a7568/bin:$PATH
cd /path/to/FairShip
pixi cvmfs build    # build (once, and again after code changes)
pixi cvmfs          # enter the environment
pixi run phlex -c workflows/pythia8_mt.jsonnet
```

