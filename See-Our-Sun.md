> #### Use Collected Image Data to Create Projection Maps of the Sun in OpenSpace

## Hackathon Findings

* tk

## Hackathon Projects

* [See Our Sun Astroheads](https://github.com/HackTheSolarSystem/SeeOurSun_astroheads) and its [presentation](https://github.com/amnh/HackTheSolarSystem/blob/master/presentations/8_SeeOurSun_astroheads.pptx)
* [See Our Sun](https://github.com/HackTheSolarSystem/SeeOurSun) and its [presentation](https://github.com/amnh/HackTheSolarSystem/blob/master/presentations/7_SeeOurSun.pptx)
* [Celeste](https://github.com/HackTheSolarSystem/Celeste) and its [presentation](https://github.com/amnh/HackTheSolarSystem/blob/master/presentations/9_HackTheSolarSystem_Celeste.pptx)

## Background

_**Please note: It is HIGHLY recommended that you download OpenSpace, install it, and play with it prior to coming to the hackathon. For this challenge you will need a special build of the software which enables solar browsing (linked below). OpenSpace is beta software, and it may take some time for you to get it running on your laptop. Save that time and do it before the hackathon! You can get support at the official OpenSpace Slack channel, see Resources at the bottom of this page.**_

We couldn't have a hackathon called "Hack The Solar System" without having a challenge centered on the literal star of our solar system: good old Sol!

Our sun is a yellow dwarf (one of billions just like it in our galaxy) and is located about 26,000 light-years from the center of the Milky Way, a hot ball of glowing gases burning at 15 million degrees Celsius at the heart of our solar system. It generates great amounts of gravity, energy, and heat and those forces can be felt to some degree all throughout the roughly 100,000 AU (astronomical units, where 1 AU is the distance from Earth to the Sun) diameter to the farthest reaches of our solar system.

You've probably heard that you can't look directly at the Sun with the naked eye, even during a solar eclipse! But now thanks to imagery from NASA's SOHO, STEREO and SDO satellites we can see what we've been missing. The Solar Dynamics Observatory (SDO) in particular is taking imagery of the Sun in multiple wavelengths all day long. This beautiful imagery is even more amazing when viewed over time (as can be seen in their [daily movies](https://sdo.gsfc.nasa.gov/data/dailymov/movie.php?q=20160713_1024_0171)).

![SDO AIA 131](https://github.com/amnh/HackTheSolarSystem/blob/master/images/latest_1024_0131.jpg)
_**[SDO AIA 131 Image](https://sdo.gsfc.nasa.gov/data/)**_

### What Is OpenSpace?

OpenSpace is free and open source interactive data visualization software designed to visualize the entire known universe and portray our ongoing efforts to investigate the cosmos. It contains the entire AMNH Digital Universe dataset, and dynamically fetches the latest data from myriad sources online every time it starts up.

Funded in part by NASA, OpenSpace brings the latest techniques from data visualization research to the general public. The software supports interactive presentation of dynamic data from observations, simulations, and space mission planning and operations. OpenSpace works on multiple operating systems, with an extensible architecture powering high resolution tiled displays and planetarium domes, and makes use of the latest graphic card technologies for rapid data throughput. In addition, OpenSpace enables simultaneous networked connections across the globe, creating opportunity for shared experiences among audiences worldwide. The OpenSpace project is led by the Science Visualization Group and Hayden Planetarium at AMNH in collaboration with dozens of institutions all across the globe, including top computational visualization groups at Linköping University in Sweden and University of Utah.

As noted above and below, we HIGHLY recommend that you download, install, and play with OpenSpace well before you come to attend the hackathon. You will save tons of time with setup and configuration that could otherwise be wasted during the short amount of time we have at the event.

_OpenSpace is funded in part by NASA under award No NNX16AB93A. Any opinions, findings, and conclusions or recommendations expressed in this material are those of the author(s) and do not necessarily reflect the views of the National Aeronautics and Space Administration._

_OpenSpace is also funded in part by the Knut & Alice Wallenberg Foundation in Sweden and the Swedish e-Science Research Centre._

---

## Solutions

Using OpenSpace's SolarBrowsing module your challenge is to develop an interface and/or pipeline for bringing solar imagery into OpenSpace. Your tasks will include obtaining data from the Helioview API, creating associated metadata for OpenSpace to read it, and triggering OpenSpace to show the data.

Some possible solutions may include:

* _**Solar browsing interface in OpenSpace.**_ Create an Interface (or update existing interface) to download imagery on demand and feed it into OpenSpace's solar browsing module.

* _**Imagery collection scripts.**_ Some utilities for fetching imagery and metadata from the SDO website.

---

## Resources

* [OpenSpace solar browsing beta download](https://drive.google.com/file/d/1CTEN5UnDaC_F2aOPMldnUKnkLPMRh3Q-/view): This is a special build that was made with the solar browsing module enabled. Download it now, before the hackathon!

* [OpenSpace sync folder for above download](https://drive.google.com/file/d/1lTq6Y25fu_Q7W06cAPA6wEt_qDS0RJRl/view)

* [OpenSpace support Slack](http://openspacesupport.slack.com/): The official support forum for OpenSpace troubleshooting and user questions.

* [OpenSpace beginning tutorials](https://www.youtube.com/playlist?list=PLzXWit_1TXsu23I8Nh2WZhN9msWG_ZbnV): A series of six short YouTube videos explaining how to fly, navigate, and view objects in OpenSpace with Carter Emmart, Director of Astrovisualization at the Hayden Planetarium. You should view at least the first four before the hackathon!

* [OpenSpace wiki documentation](http://wiki.openspaceproject.com/): All of OpenSpace's documentation.

* [OpenSpace Sun-Earth interaction example](https://www.youtube.com/watch?v=VM_6XpLR3gw&feature=youtu.be&t=470)

* [OpenSpace wiki for existing SunEarth build](http://wiki.openspaceproject.com/special/sun-earth-build)

* [Helioviewer Imagery API](https://api.helioviewer.org/docs/v2/)

### Datasets

* [SDO Imagery browser](https://sdo.gsfc.nasa.gov/data/aiahmi/)

* [SDO Raw Images](https://sdo.gsfc.nasa.gov/assets/img/browse/)

* [Example OpenSpace data folder for SOHO](https://drive.google.com/file/d/1L0qOMCHcft-Q64aXKQr7eounJst_gqzx/view)

---

> #### Challenge owner: [Micah Acinapura](https://github.com/amnh/HackTheSolarSystem/wiki/Micah-Acinapura)