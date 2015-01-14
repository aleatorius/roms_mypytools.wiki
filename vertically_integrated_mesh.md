Still in a process of development.

Files:
* [pyint_op.py](https://github.com/aleatorius/roms_mypytools/blob/master/pytools_git/pyint_op.py)
* [biomass_q.sh](https://github.com/aleatorius/roms_mypytools/blob/master/pytools_git/biomass_q.sh)
* [biomass_graph.py](https://github.com/aleatorius/roms_mypytools/blob/master/pytools_git/biomass_graph.py)

Usage:

```
python pyint_op.py -i ocean_rst_2007_03_07.nc -v phytoplankton --graphics yes
```
it prints a mass value to "variable"_mass.txt by default. And it shows the plot.
```
qsub biomass_q.sh
```
it executes:
```
if foo="$(python pyint_op.py -v $bio --graphics no -i $file -o massq.txt)"; then
```
so it prints into "variable"_massq.txt. Plot is disabled by ```--graphics no```

To plot masses:
```
/global/work/mitya/run/Arctic-20km/archive_2005_rename
python biomass_graph.py -i _massq.txt
```

Sample outputs:


![meshplot](https://github.com/aleatorius/roms_mypytools/blob/master/wiki/pyint_op.png)

![time_series](https://github.com/aleatorius/roms_mypytools/blob/master/wiki/biomass_pzd.png)
