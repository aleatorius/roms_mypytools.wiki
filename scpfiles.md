Files:

* [scpfiles.sh](https://github.com/aleatorius/roms_mypytools/blob/master/pytools_git/scpfiles.sh)
 * depends on [ncdate_re.py](https://github.com/aleatorius/roms_mypytools/blob/master/pytools_git/ncdate_re.py)
* [rename.sh](https://github.com/aleatorius/roms_mypytools/blob/master/pytools_git/rename.sh)
 * depends on [ncdate_re.py](https://github.com/aleatorius/roms_mypytools/blob/master/pytools_git/ncdate_re.py)

Usage:

```
mitya@service1:/work/mitya/run/arctic20_test> nohup ./scpfiles.sh ocean_avg* > out &
```
It moves files from one account or server to another one, renaming it by appending the last time record to the file name:

```
ocean_avg_0601.nc -> ocean_avg_0601_2009_12_29.nc
```
 
If copying is successful - files are removed from the origin (one can modify this option of course), if not - they stay. Also it checks whether the destination file exists or not. If not - it does not overwrite it and does nothing to original file. 

Pathes should be modified in the script, no arguments are provided currently.