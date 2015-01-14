Files:
* [rec_grep](https://github.com/aleatorius/roms_mypytools/blob/master/pytools_git/rec_grep)
* [grepslice](https://github.com/aleatorius/roms_mypytools/blob/master/pytools_git/grepslice.py)
  * it depends on `NCO` tool: `ncks -d`

Usage:

* rec_grep:

```
mitya@stallo-2 ROMS_data]$ python ~/pytools_git/rec_grep /global/work/mitya/ROMS_data/ERA_20km/AN_1993-2010_unlim.nc -t time -f d -dt 1995-03-12 00:00:00
you want to grep 1995-03-12 00:00:00

 In the file /global/work/mitya/ROMS_data/ERA_20km/AN_1993-2010_unlim.nc
variable time exists
(5861,)
a time record for the date_time  1995-03-12 00:00:00  exists
the record number is  3201
```

* grepslice:

```
[mitya@stallo-2 ROMS_data]$ python ~/pytools_git/grepslice.py -o out.nc -i /global/work/mitya/ROMS_data/ERA_20km/AN_1993-2010_unlim.nc -t time -f d -d 1995_03_12 
you want to grep 1995-03-12

 In the file /global/work/mitya/ROMS_data/ERA_20km/AN_1993-2010_unlim.nc
variable time exists
(5861,)
3200
```
It creates output file: `out.nc_1995_03_12.nc`

```
[mitya@stallo-2 ROMS_data]$ ncdate out.nc_1995_03_12.nc --time time
out.nc_1995_03_12.nc
time
1 9201 9201

[mitya@stallo-2 ROMS_data]$ date_time.py d 9201
with respect to a reference date    1970-01-01 
the provided date is:               1995-03-12

```