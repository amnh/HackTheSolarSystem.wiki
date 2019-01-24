> #### Use Collected Image Data to Create Projection Maps of the Sun in OpenSpace

## Background

_**Please note: It is HIGHLY recommended that you download OpenSpace, install it, and play with it prior to coming to the hackathon. OpenSpace is beta software, and it may take some time for you to get it running on your laptop. Save that time and do it before the hackathon! You can get support at the official OpenSpace Slack channel, see Resources at the bottom of this page.**_

We couldn't have a hackathon called "Hack The Solar System" without having a challenge centered on the literal star of our solar system: good old Sol!

Our sun is a yellow dwarf (one of billions just like it in our galaxy) and is located about 26,000 light-years from the center of the Milky Way, a hot ball of glowing gases burning at 15 million degrees Celsius at the heart of our solar system. It generates great amounts of gravity, energy, and heat and those forces can be felt to some degree all throughout the roughly 100,000 AU (astronomical units, where 1 AU is the distance from Earth to the Sun) diameter to the farthest reaches of our solar system.

You've probably heard that you can't look directly at the Sun with the naked eye, even during a solar eclipse! But now thanks to imagery from NASA's SOHO, STEREO and SDO satellites we can see what we've been missing. The Solar Dynamics Observatory (SDO) in particular is taking imagery of the Sun in multiple wavelengths all day long. This beautiful imagery is even more amazing when viewed over time (as can be seen in their [daily movies](https://sdo.gsfc.nasa.gov/data/dailymov/movie.php?q=20160713_1024_0171)).

### What Is OpenSpace?

OpenSpace is free and open source interactive data visualization software designed to visualize the entire known universe and portray our ongoing efforts to investigate the cosmos. It contains the entire AMNH Digital Universe dataset, and dynamically fetches the latest data from myriad sources online every time it starts up.

Funded in part by NASA, OpenSpace brings the latest techniques from data visualization research to the general public. The software supports interactive presentation of dynamic data from observations, simulations, and space mission planning and operations. OpenSpace works on multiple operating systems, with an extensible architecture powering high resolution tiled displays and planetarium domes, and makes use of the latest graphic card technologies for rapid data throughput. In addition, OpenSpace enables simultaneous networked connections across the globe, creating opportunity for shared experiences among audiences worldwide. The OpenSpace project is led by the Science Visualization Group and Hayden Planetarium at AMNH in collaboration with dozens of institutions all across the globe, including top computational visualization groups at Linköping University in Sweden and University of Utah.

As noted above and below, we HIGHLY recommend that you download, install, and play with OpenSpace well before you come to attend the hackathon. You will save tons of time with setup and configuration that could otherwise be wasted during the short amount of time we have at the event.

![](https://github.com/amnh/HackTheDeep/blob/master/images/image.png)
_**This is the caption for the image linked above**_

---

## Solutions

Using OpenSpace's SolarBrowsing module your challenge is to develop an interface and/or pipeline for bringing solar imagery into OpenSpace. Your tasks will include obtaining data from the Helioview API, creating associated metadata for OpenSpace to read it, and triggering OpenSpace to show the data.

Sun data from the SDO for solar flares; 
* Scripting for collecting images

Solar browsing module in OpenSpace - projecting imagery of the sun onto the sphere of the sun

Some possible solutions might be:

* _**Basic local projection mapping.**_ A PNG/JPEG image on the local disk could be projected onto a globe if it is already prepared in the correct format by specifying the image file at program startup.

* _**Local GDAL virtual dataset mapping.**_ A georeferenced tiff on the local disk could be added to the globe through a GDAL virtual dataset (VRT) at startup or in real-time, using GDAL tools to prepare the raw image into a georeference tiff.

* _**Real-time HTTP streaming mapping.**_ A WebMapService (WMS) could be created to load the data in real-time on-demand over http. Using GDAL tools to prepare the raw data then convert it into a streamable format and serve the data through a WMS using Apache. 

---

## Resources

* [OpenSpace 0.13.0 beta download](https://drive.google.com/file/d/1FzdqC-YtRLbTjECJ1lrEzyS-dI0e5UMk/view): The latest version of the free and open source OpenSpace software. Download it now, before the hackathon!

* [OpenSpace support Slack](http://openspacesupport.slack.com/): The official support forum for OpenSpace troubleshooting and user questions.

* [OpenSpace beginning tutorials](https://www.youtube.com/playlist?list=PLzXWit_1TXsu23I8Nh2WZhN9msWG_ZbnV): A series of six short YouTube videos explaining how to fly, navigate, and view objects in OpenSpace with Carter Emmart, Director of Astrovisualization at the Hayden Planetarium. You should view at least the first four before the hackathon!

* [OpenSpace wiki documentation](http://wiki.openspaceproject.com/): All of OpenSpace's documentation.

* [OpenSpace Sun-Earth interaction example](https://www.youtube.com/watch?v=VM_6XpLR3gw&feature=youtu.be&t=470)

* [OpenSpace wiki for existing SunEarth build](http://wiki.openspaceproject.com/special/sun-earth-build)

* [Helioviewer Imagery API](https://api.helioviewer.org/docs/v2/)

### Datasets

[SDO Imagery browser](https://sdo.gsfc.nasa.gov/data/aiahmi/)

[Example OpenSpace data folder for SOHO](https://drive.google.com/file/d/1L0qOMCHcft-Q64aXKQr7eounJst_gqzx/view)

---

> #### Challenge owner: [Micah Acinapura](https://github.com/amnh/HackTheSolarSystem/wiki/Micah-Acinapura)