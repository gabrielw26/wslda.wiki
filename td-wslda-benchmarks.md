The scalings presented here are based on our measurements.

[[_TOC_]]

# Benchmarks 
| system | code | fuctional| nwf | lattice size | np [#GPUs] | dt [$`e_F^{-1}`$]| trajectory length [$`e_F^{-1}`$] | time [sec] | cost [node-hr] |
| ------------|---|---|----|----|--------|---------|---------|---------|---------|
|summit|`td-wslda-3d`|SLDA|19,078|$`32^3`$| 96 |0.0035|1|7.79|0.0346|
|summit|`td-wslda-3d`|SLDA|35,927|$`40^3`$| 368 |0.0035|1|7.75|0.138|
|summit|`td-wslda-3d`|SLDA|64,232|$`48^3`$| 552 |0.0035|1|15.04|0.384|
|summit|`td-wslda-3d`|SLDA|217,190|$`72^3`$| 2400 |0.0035|1|44.30|4.922|
|summit|`td-wslda-3d`|SLDA|462,751|$`96^3`$| 14400 |0.0035|1|77.28|51.52|
|summit|`td-wslda-2d`|SLDA|1,196,572|$`512^2\times 16`$| 12000 |0.0035|1|33.647|18.692|

# Scalings
## Summit
### `td-wslda-3d`, SLDA, spin symmetric system
* Raw data: [td-summit-scaling-1.txt](uploads/b56e4ba36e6b80e551b03e989f184985/td-summit-scaling-1.txt)
* Gnuplot script: [td-summit-scaling-1.gp](uploads/4bb547fbfd3e814b9fc3b4d22646a88c/td-summit-scaling-1.gp)  
![td-summit-scaling-1](uploads/a55446aeebc53cec31d32e6fd78e45f8/td-summit-scaling-1.png)