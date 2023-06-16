To learn more about the Kamiak system configuration, see [here](https://hpc.wsu.edu/kamiak-hpc/what-is-kamiak/).

```
# clone repo
[gabriel.wlazowski@login-p2n02 wslda]$ git clone https://gitlab.fizyka.pw.edu.pl/wtools/cold-atoms.git
[gabriel.wlazowski@login-p2n02 wslda]$ cd cold-atoms
[gabriel.wlazowski@login-p2n02 cold-atoms]$ git checkout GW-branch 
[gabriel.wlazowski@login-p2n02 cold-atoms]$ export WSLDA=/data/lab/forbes/apps/wslda/cold-atoms
[gabriel.wlazowski@login-p2n02 cold-atoms]$ python install-templates.py kamiak
[gabriel.wlazowski@login-p2n02 cold-atoms]$ source st-project-template/env.sh
[gabriel.wlazowski@login-p2n02 cold-atoms]$ ./install-libs.sh
```