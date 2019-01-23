> #### Build a Prototype that Gathers Satellite Data and Incorporates Daily Planetary Weather into OpenSpace

## Background


High Cadence Earth / Dynamic Mars

No planet in  the Solar System is more important then Earth, and we've learned so much about our planet since reaching space.
Earth orbiting sattelites are capturing data all day long, every day. Viewing this data  allows everything visualizing our planet
to predicting the weather. NASA and NOAA's GEOS sattelites offer high cadenede global imagery available as raw imagery. While looking at individual imagery is interesting, the real power of the dat ais unlocked when viewing the imagery in sequence preojected onto an earth viewers are familiar with.  

Like Earth,	Mars also experiences atmospheric and geological processes.	We’ve come to	
understand these processes by onducting long-term observations using imaging cameras like	
the	Mars Color Imager (MARCI) onboard of NASA’s Mars Reconnaissance	Orbiter	(MRO). Over	
the	course	of	its	operation, MARCI has taken daily, kilometer-scale maps of the	Martian	
atmosphere	with the	goal of	uncovering new insights	about the meteorology of Mars. Specific	
areas of interest to scientists	include	Martian	atmospheric	dust, clouds, and polar	processes.	
MARCI also collects images in several spectral wavelengths. 

Using OpenSpace's globebrowsing module to visaulze these data sets, your challenge is to develop an interface and/or pipeline for getting this data from NASA into openspace. Currently using the GDAL library, three methods of varing complexy and usablilty could be implemented to importing this imagery. 

 - A png/jpg image on the local disk could be projected onto a globe if it is already prepared in the correct format by specifing the image file at program startup. 

 - A georeferences tiff on the local disk could be added to the globe through a VRT at startup or in realtime, using GDAL tools to prepare the raw image into a georeference tiff.

 - A WebMapService (wms) could be created to load the data in realtime ondemand over http. Using GDAL tools to prepare the raw data then convert it into a streamable format and serve the data through a WMS using Apache. 

Raw GEOS16 imagery 
ftp://ftp.nnvl.noaa.gov/GOES/ABI_TrueColor/

Raw MARCI imagery
---

Openspace docs on local VRT and WMS
http://wiki.openspaceproject.com/components/globe-browsing/build-local-dem-patches
http://wiki.openspaceproject.com/builder/wms/server-install

Martian weather

JPL HORIZONS - (NASA HORIZONS?)
* Web querying interface

Martian weather service for OpenSpace
* Brian Foo's work as a potential platform for the MWS
* [climate wall description](http://brianfoo.com/work/amnh/climate_wall.html)
* [climate wall code](https://github.com/amnh-digital/hope-climate-ia)
* Would we have a server set up at AMNH to server the MWS for OpenSpace
* "Star API" for the digital universe

https://www.pbs.org/wgbh/nova/video/martian-weather

https://www.space.com/16903-mars-atmosphere-climate-weather.html

https://www.weather.gov/fsd/mars


http://www.msss.com/msss_images/subject/weather_reports.html

http://www.msss.com/msss_images/latest_weather.html

https://pdsimage2.wr.usgs.gov/downloads/MARCI/data_B20/data_resx2/color/

Servers allocated at LIU and UoU, but no server at AMNH

![](https://github.com/amnh/HackTheDeep/blob/master/images/image.png)
_**This is the caption for the image linked above**_

---

## Solutions

Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.

Some possible solutions might be:

* _**A solution involving a thing.**_ What's the best way to make this thing?

* _**Anything else you can think of!**_

---

## Resources

* [A Link To A Resource](https://www.amnh.org/): This is a valuable resource.

---

> #### Challenge owner: [Micah Acinapura](https://github.com/amnh/HackTheSolarSystem/wiki/Micah-Acinapura)