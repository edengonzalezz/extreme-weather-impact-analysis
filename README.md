# Texas Storms Impact Analysis
## Identifying the impacts of extreme weather via power outages in Texas 2021

Author: Eden Gonzalez

![[2021 Texas power crisis](https://en.wikipedia.org/wiki/2021_Texas_power_crisis)](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSji5OjBm8honTc1YJ-eUYtCYVuFOz92UrjLO8-LetrSw&s=10)



### Background

Climate change exacerbates the frequency and intensity of extreme weather events. The winter storms that hit Texas in 2021 illustrate how these extreme weather events have undeniable consequences. In February of 2021, the three winter storm events caused a power crisis for the state of Texas. This massive blackout event resulted in at least 57 deaths across 25 counties (The University of Texas at Austin).

### Purpose

This repository identifies the impacts of these extreme winter storms in the Houston metropolitan area. This set of maps the nightlight intensities before and after the two winter storms are produced. Additionally, the analysis estimates and maps the number of homes in Houston that lost power. The analysis rests upon Visible Infrared Imaging Radiometer Suite (VIIRS) and OpenStreetMap data.  

### Repository organization


```
extreme-weather-impact-analysis
└───README.md
└───Rmd/Proj files    
└─── extreme-weather-impact-analysis.qmd 
└───.gitignore
    └───data
        └───gis_osm_buildings_a_free_1.gpkg
        └───gis_osm_roads_free_1.gpkg
        └───VNP46A1
            └───VIIRS data files
```
Data was placed in the `.gitignore` folder due to large size.


### Data access

VIIRS data was provided through NASA's Level-1 and Atmospheric Archive & Distribution System Distributed Active Archive Center ([LAADS DAAC](https://ladsweb.modaps.eosdis.nasa.gov)). This sensor is onboard the Suomi satellite and captures images of Earth day and night by using 22 different channels of light, of which are able to detect city lights. 


Road and building data come from [OpenStreetMap](https://planet.openstreetmap.org/) and was retrieved using [Geofrabrik's download sites](https://download.geofabrik.de/).

Road data is used to minimize falsely identifying areas with reduced traffic as areas without power. Building data is used to find homes that intersect with areas that are estimated to have experienced power outages greater than 200 nW cm<sup>-2</sup> sr<sup>-1</sup>. 

### Contributors
Annie Adams, Bren School of Environmental Science and Management.

### References

The University of Texas at Austin. The Timeline and Events of the February 2021 Texas Electric Grid Blackouts. https://energy.utexas.edu/ercot-blackout-2021. Accessed 21 Nov. 2026.

“2021 Texas Power Crisis.” Wikipedia, 7 Nov. 2026. Wikipedia, https://en.wikipedia.org/w/index.php?title=2021_Texas_power_crisis&oldid=1384229036.
