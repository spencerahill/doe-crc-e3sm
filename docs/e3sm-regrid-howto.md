# Regridding E3SM-NARRM data

(Created by Jimmy Booth January 2025)

## Big picture: 
Bryce shared gcm data with us that is saved is some model-native array. It is a .nc file, but there is not lat/lon information. 

To regrid, we will be using the ncremap command. It requires two input files: 
1) a “map.nc” file
2) the original data file. 

The map.nc file that gives us the most accurate info for nyc is: 
`map_northamericax4v1pg2_to_conus_0.23x0.31_aave.20200610.nc`

The syntax is: 
`ncremap -m map_northamericax4v1pg2_to_conus_0.23x0.31_aave.20200610.nc og_data.nc regridded_data.nc`


## Note for jimmy and spencer re python: 
I carried this out using a python environment that I built this with a .yaml file that is nearly identical to the one that Spencer shared with me on Jan 8, 2025 called doe-crc.yaml


## Other bits:
### Website for the model: 
https://e3sm.org/overview-of-the-north-american-regionally-refined-model-of-e3sm-version-2/


### More on regridding: 
There is another way of obtaining lat/lon data within python. Spencer tested this and compared it with the ncregrid files I made. That is how we selected the appropriate map.nc file. However, it only gives us data for CONUS. When we go to do teleconnections work, we will need to re-do the regrid with another map.nc file that Bryce shared called: 
map_northamericax4v1pg2_to_cmip6_180x360_aave.20200401.nc