# Energy
The generic form of Energy density functional (EDF) implemented in WSLDA is
```math
E=\int \mathcal{E}_{\textrm{edf}}(n,\nu,\ldots)\,d^3r-\sum_{\sigma}\int\left(\mu_{\sigma}-V_{\sigma}^{\textrm{(ext)}}(r)\right)n_{\sigma}(r)\,d^3r-\int\left(\Delta^{\textrm{(ext)}}(r)\nu^*(r)+\textrm{h.c.}\right)d^3r-\sum_{\sigma}\int \vec{v}_{\sigma}^{\textrm{(ext)}}(r)\cdot\vec{j}_{\sigma}(r)\,d^3r
```
$`\mathcal{E}_{\textrm{edf}}`$ is universal part of the function which defines a system.  
The instrictic energy is assumed to have the generic structure:
```math
E = \int \mathcal{E}_{\textrm{edf}}\,d^3r = \int\left(\mathcal{E}_{\textrm{kin}} + \mathcal{E}_{\textrm{pot}} + \mathcal{E}_{\textrm{pair}} + \mathcal{E}_{\textrm{curr}}\right)d^3r
```
where:
* `E_kin`:  
```math
E_{\textrm{kin}} = \int\mathcal{E}_{\textrm{kin}}\,d^3r = \int \sum_{\sigma=\{\uparrow,\downarrow\}}\frac{\alpha_{\sigma}}{2}\left(\tau_{\sigma}-\frac{\vec{j}_{\sigma}^2}{n_{\sigma}}\right)d^3r
```
* `E_pot`:
```math
E_{\textrm{pot}} = \int\mathcal{E}_{\textrm{pot}}\,d^3r =\int D(n_{\uparrow},n_{\downarrow}, \nu, \ldots)\,d^3r
```
* `E_pair`:
```math
E_{\textrm{pair}} = \int\mathcal{E}_{\textrm{pair}}\,d^3r =\int g(n_{\uparrow},n_{\downarrow})\nu^{\dagger}\nu\,d^3r
```
* `E_curr`:
```math
E_{\textrm{curr}} = \int\mathcal{E}_{\textrm{curr}}\,d^3r =\int \sum_{\sigma=\{\uparrow,\downarrow\}}\frac{\vec{j}_{\sigma}^2}{2n_{\sigma}}\,d^3r
```
Contributions to energies from the external potentials are:  
* `E_potext`:
```math
E_{\textrm{pot.ext}} = \int \sum_{\sigma=\{\uparrow,\downarrow\}} V_{\sigma}^{\textrm{(ext)}}(r)n_{\sigma}(r)\,d^3r
```
* `E_pairext`:
```math
E_{\textrm{pair.ext}} = -\int\left(\Delta^{\textrm{(ext)}}(r)\nu^*(r)+\textrm{h.c.}\right)d^3r
```
* `E_velext`:
```math
E_{\textrm{vel.ext}} = -\int \sum_{\sigma=\{\uparrow,\downarrow\}}\vec{v}_{\sigma}^{\textrm{(ext)}}(r)\cdot\vec{j}_{\sigma}(r)\,d^3r
```

The total energy `E_tot` is computed as the sum of all these contributions. 

# Densities 
Densities are computed according to formulas:  
* `nu`:  
![\nu(r) = \frac{1}{2}\sum_{|E_n|<E_c} u_{n,\uparrow}(r)v_{n,\downarrow}^{*}(r)( f_{\beta}(-E_n)-f_{\beta}(E_n) )](https://render.githubusercontent.com/render/math?math=%5Cnu(r)%20%3D%20%5Cfrac%7B1%7D%7B2%7D%5Csum_%7B%7CE_n%7C%3CE_c%7D%20u_%7Bn%2C%5Cuparrow%7D(r)v_%7Bn%2C%5Cdownarrow%7D%5E%7B*%7D(r)(%20f_%7B%5Cbeta%7D(-E_n)-f_%7B%5Cbeta%7D(E_n)%20))
* `rho_a`:  
![n_{\uparrow}(r)= \sum_{|E_n|<E_c}|u_{n,\uparrow}(r)|^2 f_{\beta}(E_n)](https://render.githubusercontent.com/render/math?math=n_%7B%5Cuparrow%7D(r)%3D%20%5Csum_%7B%7CE_n%7C%3CE_c%7D%7Cu_%7Bn%2C%5Cuparrow%7D(r)%7C%5E2%20f_%7B%5Cbeta%7D(E_n))
* `rho_b`:  
![n_{\downarrow}(r) = \sum_{|E_n|<E_c}|v_{n,\downarrow}(r)| f_{\beta}(-E_n)](https://render.githubusercontent.com/render/math?math=n_%7B%5Cdownarrow%7D(r)%20%3D%20%5Csum_%7B%7CE_n%7C%3CE_c%7D%7Cv_%7Bn%2C%5Cdownarrow%7D(r)%7C%20f_%7B%5Cbeta%7D(-E_n))  
* `tau_a`:  
![\tau_{\uparrow}(r) = \sum_{|E_n|<E_c}|\nabla u_{n,\uparrow}(r)| f_{\beta}(E_n)](https://render.githubusercontent.com/render/math?math=%5Ctau_%7B%5Cuparrow%7D(r)%20%3D%20%5Csum_%7B%7CE_n%7C%3CE_c%7D%7C%5Cnabla%20u_%7Bn%2C%5Cuparrow%7D(r)%7C%20f_%7B%5Cbeta%7D(E_n))  
* `tau_b`:  
![\tau_{\downarrow}(r) = \sum_{|E_n|<E_c}|\nabla v_{n,\downarrow}(r)| f_{\beta}(-E_n)](https://render.githubusercontent.com/render/math?math=%5Ctau_%7B%5Cdownarrow%7D(r)%20%3D%20%5Csum_%7B%7CE_n%7C%3CE_c%7D%7C%5Cnabla%20v_%7Bn%2C%5Cdownarrow%7D(r)%7C%20f_%7B%5Cbeta%7D(-E_n))  
* `j_a_x`, `j_a_y`, `j_a_z`:  
![\vec{j}_{\uparrow}(r) = -\sum_{|E_n|<E_c} \textrm{Im}[u_{n,\uparrow}(r)\nabla u_{n,\uparrow}^*(r)] f_{\beta}(E_n)](https://render.githubusercontent.com/render/math?math=%5Cvec%7Bj%7D_%7B%5Cuparrow%7D(r)%20%3D%20-%5Csum_%7B%7CE_n%7C%3CE_c%7D%20%5Ctextrm%7BIm%7D%5Bu_%7Bn%2C%5Cuparrow%7D(r)%5Cnabla%20u_%7Bn%2C%5Cuparrow%7D%5E*(r)%5D%20f_%7B%5Cbeta%7D(E_n))  
* `j_b_x`, `j_b_y`, `j_b_z`:  
![\vec{j}_{\downarrow}(r) = \sum_{|E_n|<E_c} \textrm{Im}[v_{n,\downarrow}(r)\nabla v_{n,\downarrow}^*(r)] f_{\beta}(-E_n)](https://render.githubusercontent.com/render/math?math=%5Cvec%7Bj%7D_%7B%5Cdownarrow%7D(r)%20%3D%20%5Csum_%7B%7CE_n%7C%3CE_c%7D%20%5Ctextrm%7BIm%7D%5Bv_%7Bn%2C%5Cdownarrow%7D(r)%5Cnabla%20v_%7Bn%2C%5Cdownarrow%7D%5E*(r)%5D%20f_%7B%5Cbeta%7D(-E_n))  
In these formulas $`E_{n}`$ denotes quasi-particle energy and $`E_c`$ is energy cut-off scale. Fermi distribution function $`f_{\beta}(E)=1/(\exp(\beta E)+1)`$ is introduced to model temperature $T=1/\beta$ effects.  

Densities are accessible for user through structure [wslda_density](https://gitlab.fizyka.pw.edu.pl/gabrielw/wslda/-/tree/public/hpc-engine/wslda_potdens.h).

# Potentials
TODO 