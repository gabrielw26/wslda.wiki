The most time-consuming part of the static codes is BdG matrix diagonalization. It is important how the BdG matrix is decomposed among the computing process in order to efficiently utilize `st-wslda` codes. The decomposition depends on the dimensionality version of the code.
 
# st-wslda-3d
The code diagonalizes one matrix per iteration of size `2*NX*NY*NZ`. The matrix is decomposed between MPI process in block-cyclic (bc) fashion. To understand the idea of bc decomposition let us suppose that our (artificial) BdG matrix has size 9x9 (in practice this cannot happen since the size will be always an even number). The code will be executed on `np=6` processes:
```bash
mpirun -np 6 ./st-wslda-3d input.txt
```
In the input file we set:
```
# BLACS grid 
p                       2
q                       3

# data block size 
mb                      2
nb                      2
```
Then the matrix will be distributed in the following fashion:  
![bc-decomp](uploads/2cffebe8b09bbb6fef13c909065b3899/bc-decomp.png)
where by colors we indicate matrix elements that are handled by different MPI processes (6 different color):
![bc-decomp-2](uploads/d5d9bf64c421faefecd6967fde32dd66/bc-decomp-2.png)
To learn more about bc decomposition see [here](http://wlazlowski.fizyka.pw.edu.pl/pdfs/dydaktyka/NTO/meeting-7.pdf). 

# st-wslda-2d

# st-wslda-1d