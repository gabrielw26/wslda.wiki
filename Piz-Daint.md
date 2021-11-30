All data presented here are based on measurements from realistic calculations executed on [Piz Daint](https://www.cscs.ch/computers/piz-daint/) system, within [PRACE](https://prace-ri.eu/) grants.

# Cost scalings
## Static code (st-wslda-2d)
* Raw data: [st-piz-daint-scaling.txt](uploads/a0867f96fc365eeaf28c38f18fcee509/st-piz-daint-scaling.txt)
* Gnuplot script: [st-piz-daint-scaling.gp](uploads/b862c1086aef9014ad027b8667b986d1/st-piz-daint-scaling.gp)
![st-piz-daint-scaling](uploads/34377818b2e3a7bd54a1409671e9f348/st-piz-daint-scaling.png)

## Time-dependent code (td-wslda-2d)
* Raw data: [td-piz-daint-scaling-1.txt](uploads/f07b48bd714b0d000cb3bfdb5df636d1/td-piz-daint-scaling-1.txt)
* Gnuplot script: [td-piz-daint-scaling-1.gp](uploads/18b85eac941001c4bf0a84cd2f079d8c/td-piz-daint-scaling-1.gp)  
![td-piz-daint-scaling-1](uploads/3e48f6233cd4088936f45ffe264c475f/td-piz-daint-scaling-1.png)

# I/O performance
## Reading checkpoint
```
# CHECKPOINT INFO: MODE=READ: DATA SIZE=     5539.54 GB
# CHECKPOINT INFO: MPI_NP_PER_IO_GROUP=24.
# CHECKPOINT INFO: READ TIME=       67.51 sec
# CHECKPOINT INFO: READ SPEED=      82.055 GB/sec
```

## Writing checkpoint
```
# CHECKPOINT INFO: MODE=WRITE: DATA SIZE=     5539.54 GB
# CHECKPOINT INFO: MPI_NP_PER_IO_GROUP=24.
# CHECKPOINT INFO: WRITE TIME=       75.60 sec
# CHECKPOINT INFO: WRITE SPEED=      73.274 GB/sec
```