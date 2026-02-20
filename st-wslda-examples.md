[[_TOC_]]

# Example 1: Unitary Fermi Gas is confined in a 1D (smooth) square well
Target: generate solution in a 1D potential well $`V_{\textrm{ext}}(x,y,z)\rightarrow V_{\textrm{ext}}(x)`$, with bulk density corresponding $`k_F=1`$.

Code: `st-wslda-1d`
 
Settings:
* [only-trap_predefines.h](uploads/5122091213e767bee5a89afbc45b7993/only-trap_predefines.h)
* [only-trap_problem-definition.h](uploads/5a7357a2d602ec450520392fcdf2e84b/only-trap_problem-definition.h)
* [only-trap_logger.h](uploads/750f361d4a09b1095d357cb3c6841043/only-trap_logger.h)
* [only-trap_input.txt](uploads/f34247597824ab74800e9d3521577fdf/only-trap_input.txt)

Output:
* [only-trap.stdout](uploads/0aeeac20397398ee3e45ae7dbbf6fcde/only-trap.stdout)

Simple plotting script:
```python
import numpy as np
import matplotlib.pyplot as plt
from wdata.io import WData, Var

data = WData.load("only-trap.wtxt")

fig, ax = plt.subplots()
ax.plot(data.xyz[0], data.rho_a[-1]*2, color='red', label=r'density', lw=3.0) # plot last frame [-1]
ax.set(xlabel='x', ylabel=r'$n(x)$')
ax2 = ax.twinx()  # instantiate a second axes that shares the same x-axis
ax2.plot(data.xyz[0], np.angle(data.delta[-1])/np.pi, color='blue', label=r'arg. of phase', lw=2.0, ls="--") # plot last frame [-1]
ax2.set(ylabel=r'$V_{ext}(x)$')
fig.legend(loc="upper left", bbox_to_anchor=(0.3,0.3), bbox_transform=ax.transAxes)
fig.savefig("only-trap.png")
```
![only-trap](uploads/545443b201c91c8424b1a075635c5451/only-trap.png)

# Example 2: Soliton in the unitary Fermi gas.
Target: on top of the Example 1 imprint soliton. 

Code: `st-wslda-1d`

Settings:
* [soliton-x0_predefines.h](uploads/e3084b524d482bc515621352fadca83c/soliton-x0_predefines.h)
* [soliton-x0_problem-definition.h](uploads/5ad3f678404f2c4514f25c6bd118924b/soliton-x0_problem-definition.h)
* [soliton-x0_logger.h](uploads/d6d215b8ea32b8080f7458f1f9fb3883/soliton-x0_logger.h)
* [soliton-x0_input.txt](uploads/1c6687fb205ee655eabb61e6d8b56a33/soliton-x0_input.txt)

Output:
* [soliton-x0.stdout](uploads/4e94c17ea973b427b4ffd7f990769a49/soliton-x0.stdout)

Simple plotting script:
```python
import numpy as np
import matplotlib.pyplot as plt
from wdata.io import WData, Var

data = WData.load("soliton-x0.wtxt")

fig, ax = plt.subplots()
ax.plot(data.xyz[0], data.rho_a[-1]*2, color='red', label=r'density', lw=3.0) # plot last frame [-1]
ax.set(xlabel='x', ylabel=r'$n(x)$')
ax2 = ax.twinx()  # instantiate a second axes that shares the same x-axis
ax2.plot(data.xyz[0], np.angle(data.delta[-1])/np.pi, color='blue', label=r'arg. of phase', lw=2.0, ls="--") # plot last frame [-1]
ax2.set(ylabel=r'$Arg[\Delta](x)/\pi$')
fig.legend(loc="upper left", bbox_to_anchor=(0.15,0.3), bbox_transform=ax.transAxes)
fig.savefig("soliton-x0.png")
```

![soliton-x0](uploads/927457810c8d21c7ee1f80d5a67342a3/soliton-x0.png)

# Example 3: Unitary Fermi Gas confined in 2D harmonic trap
Target: find a static solution of a gas confined in a harmonic trap:
```math
V_{\textrm{ext}}(x,y,z) = \frac{m\omega_x^2 x^2}{2} + \frac{m\omega_y^2 y^2}{2}
```

Code: `st-wslda-2d`

Note: in the computation, a smoothed harmonic potential was used, see Fig. 4 of [ 	arXiv:1711.05803](https://arxiv.org/pdf/1711.05803.pdf)

Settings:
* [trap-2d_predefines.h](uploads/b4d366997fb0deef85c50832144d7027/trap-2d_predefines.h)
* [trap-2d_problem-definition.h](uploads/d552b6f368d519e04ab045038e97e012/trap-2d_problem-definition.h)
* [trap-2d_logger.h](uploads/a715008f862ed1c55da2f0421fe84dbe/trap-2d_logger.h)
* [trap-2d_input.txt](uploads/53fe786f2f071bf899e567c9b7dc2c28/trap-2d_input.txt)

Output:
* [trap-2d.stdout](uploads/499cb8b33e5fa2a1d6188b49d8e99233/trap-2d.stdout)
![image](uploads/0409af54e5a048b0a596d4ad70004c2c/image.png)

# Archival examples
For other examples, you can see [here](st-wslda-examples-archival).