Files:
* [list_date.sh](https://github.com/aleatorius/roms_mypytools/blob/master/pytools_git/list_date.sh)
* [ncdate_full](https://github.com/aleatorius/roms_mypytools/blob/master/pytools_git/ncdate_full)
* [read_list.sh](https://github.com/aleatorius/roms_mypytools/blob/master/pytools_git/read_list.sh)

Instruction:

```
/global/work/mitya/yoshie
/global/work/mitya/yoshie/list_date.sh
```
[list_date.sh](https://github.com/aleatorius/roms_mypytools/blob/master/pytools_git/list_date.sh) generates txt file 'outlist' - which contains dates, files and record numbers, e.g.:
```
1993 07 17 1 /global/work/apn/Arctic-4km_results/1993_2010_jens/ocean_avg_0001_1993_07_26.nc
1993 07 18 2 /global/work/apn/Arctic-4km_results/1993_2010_jens/ocean_avg_0001_1993_07_26.nc
1993 07 19 3 /global/work/apn/Arctic-4km_results/1993_2010_jens/ocean_avg_0001_1993_07_26.nc
1993 07 20 4 /global/work/apn/Arctic-4km_results/1993_2010_jens/ocean_avg_0001_1993_07_26.nc
1993 07 21 5 /global/work/apn/Arctic-4km_results/1993_2010_jens/ocean_avg_0001_1993_07_26.nc
1993 07 22 6 /global/work/apn/Arctic-4km_results/1993_2010_jens/ocean_avg_0001_1993_07_26.nc
1993 07 23 7 /global/work/apn/Arctic-4km_results/1993_2010_jens/ocean_avg_0001_1993_07_26.nc
1993 07 24 8 /global/work/apn/Arctic-4km_results/1993_2010_jens/ocean_avg_0001_1993_07_26.nc
1993 07 25 9 /global/work/apn/Arctic-4km_results/1993_2010_jens/ocean_avg_0001_1993_07_26.nc
1993 07 26 10 /global/work/apn/Arctic-4km_results/1993_2010_jens/ocean_avg_0001_1993_07_26.nc
1993 07 27 1 /global/work/apn/Arctic-4km_results/1993_2010_jens/ocean_avg_0002_1993_08_05.nc
1993 07 28 2 /global/work/apn/Arctic-4km_results/1993_2010_jens/ocean_avg_0002_1993_08_05.nc
1993 07 29 3 /global/work/apn/Arctic-4km_results/1993_2010_jens/ocean_avg_0002_1993_08_05.nc
1993 07 30 4 /global/work/apn/Arctic-4km_results/1993_2010_jens/ocean_avg_0002_1993_08_05.nc
1993 07 31 5 /global/work/apn/Arctic-4km_results/1993_2010_jens/ocean_avg_0002_1993_08_05.nc
1993 08 01 6 /global/work/apn/Arctic-4km_results/1993_2010_jens/ocean_avg_0002_1993_08_05.nc
1993 08 02 7 /global/work/apn/Arctic-4km_results/1993_2010_jens/ocean_avg_0002_1993_08_05.nc
1993 08 03 8 /global/work/apn/Arctic-4km_results/1993_2010_jens/ocean_avg_0002_1993_08_05.nc

```
It depends on: [ncdate_full](https://github.com/aleatorius/roms_mypytools/blob/master/pytools_git/ncdate_full)

[read_list.sh](https://github.com/aleatorius/roms_mypytools/blob/master/pytools_git/read_list.sh) 
reads outlist and generates data for specified years and months. There are tmp files for a control:

out_"month"_"year" lists all the files for a specified month and year, together with records range:

```
file /global/work/apn/Arctic-4km_results/1993_2010_jens/ocean_avg_0026_1994_04_02.nc record 9 10
file /global/work/apn/Arctic-4km_results/1993_2010_jens/ocean_avg_0027_1994_04_12.nc record 1 10
file /global/work/apn/Arctic-4km_results/1993_2010_jens/ocean_avg_0028_1994_04_22.nc record 1 10
file /global/work/apn/Arctic-4km_results/1993_2010_jens/ocean_avg_0029_1994_05_02.nc record 1 8

```

N.B. For current arictic 4km dataset this script doesn't generate averages for 2005.09  - because of variations in number of variables - ageice. (it is ok when variable appears - like mixing coefs in 2006.01, because it generates the list from the first netcdf) It issues an ERROR message. One can read out_temp to see which file and records should be processed - and delete or add some variable to netcdfs to get consistency for ncra for particular months

 Also it should be run as a batch job - because  for ncra tool 120Gb of monthly data is on a verge of its capabilities. It is not very optimal now - but it works. The time it takes to generate data is totally unpredictable - depends on memory usage on particular node you are in. so it can take 20 minuts for a month - or 70 minuts. On a login node it will most likely crash,thus better submit as a job.
