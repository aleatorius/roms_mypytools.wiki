## Transections

Files:

* [pytrans_write.py](https://source.uit.no/mitya/pytools_git/blob/master/pytrans_write.py) 
* [pytrans_read.py](https://source.uit.no/mitya/pytools_git/blob/master/pytrans_read.py)

Copy files [pytrans_write.py](https://source.uit.no/mitya/pytools_git/blob/master/pytrans_write.py) and [pytrans_read.py](https://source.uit.no/mitya/pytools_git/blob/master/pytrans_read.py) to your directory.

Usage:
 
```
python pytrans_write.py -i ocean_avg_0013.nc -v salt &
```
Leftclicks add vertices to the line - it results to a segmented line. Line can pass through masked area.

A rightclick puts this process to the end - it results to a transectional vertical plot plus to s-layers plot and txt file `segments`. 
A double click kills all graphics windows.

NB: If one starts a new line - old txt file will be rewritten.

Segments can be read by (txt file `segments` is read by default)
```
python pytrans_read.py -i ocean_avg_0013.nc -v temp &
```
The txt-file `segments` should be renamed if the specific path is required for further usage (to plot other variables or for another date).

This renamed txt file, e.g. `segments_fram`, can be passed to pytrans_read.py as an argument with `-is` prefix:
```
 python pytrans_read.py -i ocean_avg_0013.nc -v salt -is segments_fram &
```
File `segments` can be modified manually, pay attention that lat lon written by `pytrans_write.py`are optional - they are just for reference - they are not read. So the content of this file should look like:
```
(100,10)
(300,240)
(67,123)
```


There are some other options available:
```
 python pytrans_read.py -i ocean_avg_0013.nc -v salt --extras yes --contourf yes --interpolate no & 
```

### Sample outputs:

![](https://github.com/aleatorius/roms_mypytools/blob/master/pytrans1.png)

`--extras yes`
![pytrans](https://github.com/aleatorius/roms_mypytools/blob/master/pytrans2.png)


`--interpolate yes`
![pytrans](https://github.com/aleatorius/roms_mypytools/blob/master/pytrans3.png)

`--contourf yes`
![pytrans](https://github.com/aleatorius/roms_mypytools/blob/master/pytrans4.png)