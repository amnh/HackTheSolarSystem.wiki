> #### Build a Prototype Server System that Gathers Satellite Data and Incorporates Daily Planetary Weather into OpenSpace

## Hackathon Findings

* tk

## Hackathon Projects

* [GS Weather Check](https://github.com/HackTheSolarSystem/goldmansachs-gs-weather-check-on-earth-and-mars) and its [presentation](https://github.com/amnh/HackTheSolarSystem/blob/master/presentations/5_goldmansachs-gs-weather-check-on-earth-and-mars.pptx)
* [Celeste](https://github.com/HackTheSolarSystem/Celeste) and its [presentation](https://github.com/amnh/HackTheSolarSystem/blob/master/presentations/9_HackTheSolarSystem_Celeste.pptx)
* [Team Watney](https://github.com/HackTheSolarSystem/TeamWatney) and its [presentation](https://github.com/amnh/HackTheSolarSystem/blob/master/presentations/6_TeamWatney.pptx)

## Background

_**Please note: It is HIGHLY recommended that you download OpenSpace, install it, and play with it prior to coming to the hackathon. OpenSpace is beta software, and it may take some time for you to get it running on your laptop. Save that time and do it before the hackathon! You can get support at the official OpenSpace Slack channel, see Resources at the bottom of this page.**_

No planet in the Solar System is more important than our home planet of Earth, and we've learned so much about our planet since we began our exploration of outer space. Since the launch of Sputnik over 60 years ago, there are now thousands of satellites orbiting the Earth, and they are capturing huge volumes of data every day, all day long. Viewing this data allows us to do all sorts of things ranging from visualizing the entire surface of our planet to predicting the weather. NASA and NOAA's GOES satellites offer high cadence (rapidly updating) global images available as raw imagery. While looking at individual images is interesting, the real power of the imagery data are unlocked when viewing the imagery in sequence, projected onto the globe of the Earth that viewers are familiar with.

![GOES](https://github.com/amnh/HackTheSolarSystem/blob/master/images/20190251915_GOES16-ABI-FD-GEOCOLOR-1808x1808.jpg)
_**[GOES East Full Disk View - GeoColor : 25 Jan 2019 - 1915 GMT](https://www.star.nesdis.noaa.gov/GOES/index.php)**_

Like Earth, our neighbor Mars also experiences atmospheric and geological processes. Here's a quick PBS NOVA video primer on [Martian weather](https://www.pbs.org/wgbh/nova/video/martian-weather) and some facts and figures from Space.com about [Martian meteorology](https://www.space.com/16903-mars-atmosphere-climate-weather.html)!

We've come to understand these processes by conducting long-term observations using imaging cameras like the [Mars Color Imager (MARCI)](https://mars.nasa.gov/mro/mission/instruments/marci/) onboard of [NASA's Mars Reconnaissance Orbiter (MRO)](https://mars.nasa.gov/mro). Over the course of its operation, MARCI has taken daily, kilometer-scale maps of the Martian	atmosphere with the goal of uncovering new insights about the meteorology of Mars. Specific areas of interest to scientists include Martian atmospheric dust, clouds, and polar processes. MARCI also collects images in several spectral wavelengths, which could translate into multiple views on layers in OpenSpace.

![MARCI](https://github.com/amnh/HackTheSolarSystem/blob/master/images/PIA22487.jpg)
_**[Mars Before and After Dust Storm](https://photojournal.jpl.nasa.gov/catalog/PIA22487)**_

### What Is [OpenSpace](http://openspaceproject.com/)?

OpenSpace is free and open source interactive data visualization software designed to visualize the entire known universe and portray our ongoing efforts to investigate the cosmos. It contains the entire AMNH Digital Universe dataset, and dynamically fetches the latest data from myriad sources online every time it starts up.

Funded in part by NASA, OpenSpace brings the latest techniques from data visualization research to the general public. The software supports interactive presentation of dynamic data from observations, simulations, and space mission planning and operations. OpenSpace works on multiple operating systems, with an extensible architecture powering high resolution tiled displays and planetarium domes, and makes use of the latest graphic card technologies for rapid data throughput. In addition, OpenSpace enables simultaneous networked connections across the globe, creating opportunity for shared experiences among audiences worldwide. The OpenSpace project is led by the Science Visualization Group and Hayden Planetarium at AMNH in collaboration with dozens of institutions all across the globe, including top computational visualization groups at Linköping University in Sweden and University of Utah.

As noted above and below, we HIGHLY recommend that you download, install, and play with OpenSpace well before you come to attend the hackathon. You will save tons of time with setup and configuration that could otherwise be wasted during the short amount of time we have at the event.

_OpenSpace is funded in part by NASA under award No NNX16AB93A. Any opinions, findings, and conclusions or recommendations expressed in this material are those of the author(s) and do not necessarily reflect the views of the National Aeronautics and Space Administration._

_OpenSpace is also funded in part by the Knut & Alice Wallenberg Foundation in Sweden and the Swedish e-Science Research Centre._

---

## Solutions

Using OpenSpace's globebrowsing module to visualize these data sets, your challenge is to develop an interface and/or pipeline for getting this data from NASA into OpenSpace. Currently using the GDAL library, three methods of varying complexity and usability could be implemented to importing this imagery.

Some possible solutions might be:

* _**Basic local projection mapping.**_ A PNG/JPEG image on the local disk could be projected onto a globe if it is already prepared in the correct format by specifying the image file at program startup.

* _**Local GDAL virtual dataset mapping.**_ A georeferenced tiff on the local disk could be added to the globe through a GDAL virtual dataset (VRT) at startup or in real-time, using GDAL tools to prepare the raw image into a georeference tiff.

* _**Real-time HTTP streaming mapping.**_ A WebMapService (WMS) could be created to load the data in real-time on-demand over http. Using GDAL tools to prepare the raw data then convert it into a streamable format and serve the data through a WMS using Apache. 

Additionally, you could potentially build off of work done by Brian Foo at the Science Visualization Group based on the platform used for the Interactive Climate Wall in the Hall of Planet Earth.

* [HoPE Climate Wall description](http://brianfoo.com/work/amnh/climate_wall.html)

* [HoPE Climate Wall code](https://github.com/amnh-digital/hope-climate-ia)

---

## Resources

* [OpenSpace 0.13.0 beta download](https://drive.google.com/file/d/17FEPv0jaeWwAiOtBLY2Mra2KrMGaBxXm/view): The latest version of the free and open source OpenSpace software. Download it now, before the hackathon!

* [OpenSpace support Slack](http://openspacesupport.slack.com/): The official support forum for OpenSpace troubleshooting and user questions.

* [OpenSpace beginning tutorials](https://www.youtube.com/playlist?list=PLzXWit_1TXsu23I8Nh2WZhN9msWG_ZbnV): A series of six short YouTube videos explaining how to fly, navigate, and view objects in OpenSpace with Carter Emmart, Director of Astrovisualization at the Hayden Planetarium. You should view at least the first four before the hackathon!

* [OpenSpace wiki documentation](http://wiki.openspaceproject.com/): All of OpenSpace's documentation.

* [OpenSpace GlobeBrowsing dataset formats and info about temporal datasets](http://wiki.openspaceproject.com/components/globe-browsing/readable-datasets)

* [Building GDAL virtual datasets (VRT)](http://wiki.openspaceproject.com/components/globe-browsing/build-local-dem-patches)

* [Configuring an OpenSpace Web Map Server (WMS)](http://wiki.openspaceproject.com/builder/wms/server-install)

### Datasets

* [Malin Space Science Systems MRO MARCI Weekly Weather Reports](http://www.msss.com/msss_images/subject/weather_reports.html)

* [Raw GOES-16 imagery](ftp://ftp.nnvl.noaa.gov/GOES/ABI_TrueColor/)

* [Raw MARCI imagery](https://pdsimage2.wr.usgs.gov/downloads/MARCI/data_B20/data_resx2/color/)

* [Raw MARCI PDS data volumes](https://pds-imaging.jpl.nasa.gov/data/mro/mars_reconnaissance_orbiter/marci/)

* [Raw MRO PDS data volumes (includes links to above)](https://pds-imaging.jpl.nasa.gov/volumes/mro.html)

---

> #### Challenge owner: [Micah Acinapura](https://github.com/amnh/HackTheSolarSystem/wiki/Micah-Acinapura)