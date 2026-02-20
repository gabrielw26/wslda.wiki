# General info
The spirit of the SLDA method is to exploit only local densities during computation. This feature makes the method an excellent candidate for utilizing multithreading computing units like GPUs. Instead of iterating over all lattice points (case of CPU implementation), we can create a number of lattice points `NX x NY x NZ` concurrent and independent threads, and assign to every single thread all operations related to one point, either in position or momentum space, see Fig. below. Switching between spaces is performed by a parallel cuFFT implementation, which is even more than 100 times faster than a CPU implementation (like FFTW). 

![td-pscheme](uploads/b20710aa7608e7240a6f36aa32ac5659/td-pscheme.png)

# MPI space and GPUs
Time-dependent codes evolve quasiparticle wave functions (qpwfs), whose number depends mainly on the lattice size and the cutoff energy `ec`. The number of wave-functions is printed under the name `nwf`, for example:
```
# INIT2: nwf=46032 wave-functions to scatter
```
Quasiparticle wave functions are distributed uniformly among `np` MPI processes. For example, if the above example is executed on `np=16`, then each process is responsible for evolving `nwfip = 46032/16 = 2877`. Qpwfs are evolved by GPUs. It requires that each MPI process be assigned a GPU. Suppose the code is executed on `4 nodes`, each with `4 GPUs`. Consider the following execution command:
```bash
mpiexec -ppn 4 -np 16 ./td-wslda-2d input.txt
```
where:  
* `ppn`: processes per node,
* `np`: number of processes,
*  in input file: `gpuspernode 4`.
When executing the code, the following mapping `MPI Process <--> GPU` will be applied:  

![td-scheme-2](uploads/392f47833c1d499edf7ce504cfbf277f/td-scheme-2.png)
 
In this case, each MPI process is connected to one GPU.     
Alternatively, one can use:
```bash
mpiexec -ppn 8 -np 32 ./td-wslda-2d input.txt
``` 
and distribution will be as follows:
![td-scheme](uploads/c6f4cd2418855a360754cb5baaaf6f0c/td-scheme.png) 

In this case, each GPU evolves qpwfs of two MPI processes.  

To learn more about `MPI <--> GPU` mapping, see: [Configuring GPU machine](Configuring-GPU-machine).

# Number of MPI processes per GPU: performance notes
If the number of lattice points:
* 3d code: `N = NX x NY x NZ`,
* 2d code: `N = NX x NY`,
* 1d code: `N = NX`,

satisfy the following criteria: `N >> number_of_CUDA_cores`, then it is recommended to run the code with the number of MPI processes equal to the number of GPUs, i.e., each GPU is assigned to only one MPI process. The number of CUDA cores depends on the GPU type, but it is typically a few thousand. If the condition is not satisfied, the user may consider assigning multiple MPI processes to a single GPU, as this can improve performance. 
