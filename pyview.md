2d mesh plot along specified s-coordinate (--vert)

File:
* [pyview](https://source.uit.no/mitya/pytools_git/blob/master/pyview)

Usage:
```
               [mitya@stallo-1 1993_2010_jens]$ pyview -h
pyview [-h] [-i INF] [-v VARIABLE] [-f TIME_F] [--time_rec TIME_REC]
              [--time TIME] [--vert VERT] [--xzoom XZOOM] [--yzoom YZOOM]
              [--var_min VAR_MIN] [--var_max VAR_MAX]
 
pyview 0.1
 
optional arguments:
  -h, --help           show this help message and exit
  -i INF               input file
  -v VARIABLE          variable
  -f TIME_F            time format
  --time_rec TIME_REC  time rec
  --time TIME          time counter
  --vert VERT          vertical coordinate number
  --xzoom XZOOM        zoom along x(?) direction, range is defined in percents
  --yzoom YZOOM        zoom along y(?) direction, range is defined in percents
  --var_min VAR_MIN    minimum value of variable
  --var_max VAR_MAX    minimum value of variable
```

```--vert 0``` gives a bottom sigma layer (rho-points), ```--vert 34``` gives surface layer (in our ROMS appas, where there is 35 vertical layers). The latest case is the default one.

Example:
```
pyview -i ocean_avg_0603_2010_01_18.nc -v hice --xzoom 0:50 --yzoom 50:100
python ~/pytools_git/pyview -i archive_2005_rename/ocean_avg_0013_2005_05_26.nc -v NO3 --vert 0
python ~/pytools_git/pyview -i archive_2005_rename/ocean_avg_0013_2005_05_26.nc -v NO3 --vert 30
```

### Sample outputs:

`--vert 0`
![pyview](https://github.com/aleatorius/roms_mypytools/blob/master/pyview1.png)

`--vert 30`
![pyview](https://github.com/aleatorius/roms_mypytools/blob/master/pyview2.png)
