> #### Use Collected Image Data to Create Projection Maps of the Sun in OpenSpace

## Background

_**Please note: It is HIGHLY recommended that you download OpenSpace, install it, and play with it prior to coming to the hackathon. OpenSpace is beta software, and it may take some time for you to get it running on your laptop. Save that time and do it before the hackathon! You can get support at the official OpenSpace Slack channel, see Resources at the bottom of this page.**_

Don't look directly at the Sun! Now thanks to imagery from NASA's SOHO, STEREO and SDO sattelites we can do just that. The Solar Dynamics Observatory (SDO) in particular is taking imagery of the sun in multiple wavelengths all day long. This beautiful imagery is even more amazing when viewed over time (as can be seen in their daily movies https://sdo.gsfc.nasa.gov/data/dailymov/movie.php?q=20160713_1024_0171). 

Using OpenSpace's SolarBrowsing module your challenge is to develop an interface and/or pipeline for bring solar imagery into OpenSpace. Your tasks will include obtaining data from the Helioview api, creating assocaiated meta data for openspace to read it, and triggering openspace to show the data. 

SDO Imagery browser - https://sdo.gsfc.nasa.gov/data/aiahmi/
Helioviewer Imagery API - https://api.helioviewer.org/docs/v2/
OpenSpace interaction example: https://www.youtube.com/watch?v=VM_6XpLR3gw&feature=youtu.be&t=470
OpenSpace wiki for existing SunEarth build - http://wiki.openspaceproject.com/special/sun-earth-build
Example OpenSpace data folder for SOHO - https://drive.google.com/file/d/1L0qOMCHcft-Q64aXKQr7eounJst_gqzx/view

Email Micah the text of the Martian challenge
* How to prep it to be loadable into OpenSpace

OpenSpace challenge with Unity converter for SPICE
* Parser - xyz and time, some standard thing like a JSON

World Wide Telescope - 2D version of OpenSpace

Sun data from the SDO for solar flares; 
* Scripting for collecting images

Solar browsing module in OpenSpace - projecting imagery of the sun onto the sphere of the sun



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



> #### Build a Prototype Server System that Gathers Satellite Data and Incorporates Daily Planetary Weather into OpenSpace

## Background

_**Please note: It is HIGHLY recommended that you download OpenSpace, install it, and play with it prior to coming to the hackathon. OpenSpace is beta software, and it may take some time for you to get it running on your laptop. Save that time and do it before the hackathon! You can get support at the official OpenSpace Slack channel, see Resources at the bottom of this page.**_

No planet in the Solar System is more important than our home planet of Earth, and we've learned so much about our planet since we began our exploration of outer space. Since the launch of Sputnik over 60 years ago, there are now thousands of satellites orbiting the Earth, and they are capturing huge volumes of data every day, all day long. Viewing this data allows us to do all sorts of things ranging from visualizing the entire surface of our planet to predicting the weather. NASA and NOAA's GEOS satellites offer high cadence (rapidly updating) global images available as raw imagery. While looking at individual images is interesting, the real power of the imagery data are unlocked when viewing the imagery in sequence, projected onto the globe of the Earth that viewers are familiar with.

Like Earth, our neighbor Mars also experiences atmospheric and geological processes. Here's a quick PBS NOVA video primer on [Martian weather](https://www.pbs.org/wgbh/nova/video/martian-weather) and some facts and figures from Space.com about [Martian meteorology](https://www.space.com/16903-mars-atmosphere-climate-weather.html)!

We've come to understand these processes by conducting long-term observations using imaging cameras like the [Mars Color Imager (MARCI)](https://mars.nasa.gov/mro/mission/instruments/marci/) onboard of [NASA's Mars Reconnaissance Orbiter (MRO)](https://mars.nasa.gov/mro). Over the course of its operation, MARCI has taken daily, kilometer-scale maps of the Martian	atmosphere with the goal of uncovering new insights about the meteorology of Mars. Specific areas of interest to scientists include Martian atmospheric dust, clouds, and polar processes. MARCI also collects images in several spectral wavelengths, which could translate into multiple views on layers in OpenSpace.

### What Is OpenSpace?

OpenSpace is free and open source interactive data visualization software designed to visualize the entire known universe and portray our ongoing efforts to investigate the cosmos. It contains the entire AMNH Digital Universe dataset, and dynamically fetches the latest data from myriad sources online every time it starts up.

Funded in part by NASA, OpenSpace brings the latest techniques from data visualization research to the general public. The software supports interactive presentation of dynamic data from observations, simulations, and space mission planning and operations. OpenSpace works on multiple operating systems, with an extensible architecture powering high resolution tiled displays and planetarium domes, and makes use of the latest graphic card technologies for rapid data throughput. In addition, OpenSpace enables simultaneous networked connections across the globe, creating opportunity for shared experiences among audiences worldwide. The OpenSpace project is led by the Science Visualization Group and Hayden Planetarium at AMNH in collaboration with dozens of institutions all across the globe, including top computational visualization groups at Linköping University in Sweden and University of Utah.

As noted above and below, we HIGHLY recommend that you download, install, and play with OpenSpace well before you come to attend the hackathon. You will save tons of time with setup and configuration that could otherwise be wasted during the short amount of time we have at the event.

![](https://github.com/amnh/HackTheDeep/blob/master/images/image.png)
_**This is the caption for the image linked above**_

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

* [OpenSpace 0.13.0 beta download](https://drive.google.com/file/d/1FzdqC-YtRLbTjECJ1lrEzyS-dI0e5UMk/view): The latest version of the free and open source OpenSpace software. Download it now, before the hackathon!

* [OpenSpace support Slack](http://openspacesupport.slack.com/): The official support forum for OpenSpace troubleshooting and user questions.

* [OpenSpace beginning tutorials](https://www.youtube.com/playlist?list=PLzXWit_1TXsu23I8Nh2WZhN9msWG_ZbnV): A series of six short YouTube videos explaining how to fly, navigate, and view objects in OpenSpace with Carter Emmart, Director of Astrovisualization at the Hayden Planetarium. You should view at least the first four before the hackathon!

* [OpenSpace wiki documentation](http://wiki.openspaceproject.com/): All of OpenSpace's documentation.

* [Building GDAL virtual datasets (VRT)](http://wiki.openspaceproject.com/components/globe-browsing/build-local-dem-patches)

* [Configuring an OpenSpace Web Map Server (WMS)](http://wiki.openspaceproject.com/builder/wms/server-install)

### Datasets

[Malin Space Science Systems MRO MARCI Weekly Weather Reports](http://www.msss.com/msss_images/subject/weather_reports.html)

[Raw GEOS16 imagery](ftp://ftp.nnvl.noaa.gov/GOES/ABI_TrueColor/)

[Raw MARCI imagery](https://pdsimage2.wr.usgs.gov/downloads/MARCI/data_B20/data_resx2/color/)

---

> #### Challenge owner: [Micah Acinapura](https://github.com/amnh/HackTheSolarSystem/wiki/Micah-Acinapura)