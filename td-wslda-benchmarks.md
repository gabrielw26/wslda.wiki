Scalings presented here are based on our measurements  

[[_TOC_]]

# Benchmarks 
| system | code | fuctional| nwf | lattice size | np [#GPUs] | dt [$`e_F^{-1}`$]| trajectory length [$`e_F^{-1}`$] | time [sec] | cost [node-hr] |
| ------------|---|---|----|----|--------|---------|---------|---------|---------|
|summit|`td-wslda-3d`|SLDA|19,078|$`32^3`$| 96 |0.0035|1|7.79|0.0346|
|summit|`td-wslda-3d`|SLDA|64,232|$`48^3`$| 552 |0.0035|1|15.04|0.384|
|summit|`td-wslda-3d`|SLDA|217,190|$`72^3`$| 2400 |0.0035|1|44.30|4.922|

# Scalings
## Summit
### `td-wslda-3d`, SLDA, spin symmetric system
* Raw data: [td-summit-scaling-1.txt](uploads/649b420ae0b19c38e1ad242dd34f02be/td-summit-scaling-1.txt)
* Gnuplot script: [td-summit-scaling-1.gp](uploads/4bb547fbfd3e814b9fc3b4d22646a88c/td-summit-scaling-1.gp)  
![td-summit-scaling-1](uploads/076a93bcb9d30663426047c6974d8452/td-summit-scaling-1.png)