All data presented here are based on measurements from realistic calculations executed on [Summit](https://docs.olcf.ornl.gov/systems/summit_user_guide.html) system, within the ALCC grant [Quantum Turbulence in Fermi Superfluids](https://www.olcf.ornl.gov/web-project/quantum-turbulence-in-fermi-superfluids/).
# Cost scalings
## Static code
* Raw data: [summit-scaling.txt](uploads/703387968474185a5966643ceb5591c6/summit-scaling.txt)
* Gnuplot script: [summit-scaling.gp](uploads/7fc8391f39d6b9d48a6fee8b38c7b3a5/summit-scaling.gp)
![summit-scaling](https://gitlab.fizyka.pw.edu.pl/wtools/wslda/raw/public/tex/scalings/summit/st-summit-scaling.png)

## Time-dependent code
* Raw data: [td-summit-scaling-1.txt](uploads/b56e4ba36e6b80e551b03e989f184985/td-summit-scaling-1.txt)
* Gnuplot script: [td-summit-scaling-1.gp](uploads/4bb547fbfd3e814b9fc3b4d22646a88c/td-summit-scaling-1.gp)  
![td-summit-scaling-1](uploads/a55446aeebc53cec31d32e6fd78e45f8/td-summit-scaling-1.png)

# Strong scaling
![W-SLDA_td-wslda-3d__SLDA__spin-symmetry__72_3__SUMMIT_](uploads/7b100fed6265aff048a7fca3d543ae54/W-SLDA_td-wslda-3d__SLDA__spin-symmetry__72_3__SUMMIT_.png)

# I/O performance
## Reading checkpoint
```
# LOADING CHECKPOINT
# CHECKPOINT INFO: MODE=READ: DATA SIZE=    46741.09 GB
# CHECKPOINT INFO: MPI_NP_PER_IO_GROUP=24.
# CHECKPOINT INFO: READ TIME=       29.68 sec
# CHECKPOINT INFO: READ SPEED=    1574.783 GB/sec
```

## Writing checkpoint
```
# CHECKPOINT INFO: MODE=WRITE: DATA SIZE=    46741.09 GB
# CHECKPOINT INFO: MPI_NP_PER_IO_GROUP=24.
# CHECKPOINT INFO: WRITE TIME=       44.64 sec
# CHECKPOINT INFO: WRITE SPEED=    1047.006 GB/sec
```