> #### Adapt the Open Source NASA Ames Stereo Pipeline for Radar Stereo Images

## Hackathon Findings

* tk

## Hackathon Projects

* [Hidden Face Of Venus](https://github.com/HackTheSolarSystem/amnh2019-hacksolar-hiddenvenus-) and its [presentation](https://github.com/amnh/HackTheSolarSystem/blob/master/presentations/10_amnh2019-hacksolar-hiddenvenus.pptx)

## Background

Venus is a dim and scorched world of intense heat and volcanism, with temperatures hot enough to melt lead. Similar in structure and size to Earth, Venus spins slowly in the opposite direction of most planets; on Venus, the sun rises in the West and sets in the East, and one day lasts 243 Earth days! The planet has a thick, toxic atmosphere which traps heat in a runaway "greenhouse effect" and makes it nearly impossible to observe its hidden surface features. 

The [Magellan spacecraft](https://nssdc.gsfc.nasa.gov/nmc/spacecraft/display.action?id=1989-033B), named after the sixteenth-century Portuguese-born explorer whose expedition first circumnavigated the Earth, was launched May 4, 1989, and arrived at Venus on August 10, 1990. Magellan's solid rocket motor placed it into a near-polar elliptical orbit around the planet. During the first 8-month [mapping cycle around Venus](https://en.m.wikipedia.org/wiki/Mapping_of_Venus), Magellan collected radar images of 84 percent of the planet's surface, with resolution 10 times better than that of the earlier Soviet Venera 15 and 16 missions.

![](https://github.com/amnh/HackTheSolarSystem/blob/master/images/terrain-of-venus-hero-2460x1384_wideexact_2460.jpg)
_**A Venus surface image produced by the JPL Multimission Image Processing Laboratory by Eric De Jong, Jeff Hall, Myche McAuley, and Randy Kirk of the United States Geological Survey, and is a single frame from a movie released at a Magellan news conference.**_

Altimetry and radiometry measurements were also made, yielding information about the surface topography and electrical characteristics. Magellan's [synthetic-aperture radar (SAR)](https://en.wikipedia.org/wiki/Synthetic-aperture_radar) imagery gave us glimpses through the planet's clouds that reveal its volcanoes and deformed mountains; and in recent years, Earth-based radar systems have filled in all the gaps that Magellan didn't catch on its mission.

Left and right facing radar images of Venus surface could be combined to produce accurate topographic maps. The open source [NASA Ames Stereo Pipeline](https://ti.arc.nasa.gov/tech/asr/groups/intelligent-robotics/ngt/stereo/) cannot handle radar stereo images. Can we adapt it to do so, create Digital Elevation Maps, and put them into OpenSpace? This [paper on production of digital elevation models from stereo](https://www.sciencedirect.com/science/article/abs/pii/S0924271616300107) may be helpful!

### What Is [OpenSpace](http://openspaceproject.com/)?

OpenSpace is free and open source interactive data visualization software designed to visualize the entire known universe and portray our ongoing efforts to investigate the cosmos. It contains the entire AMNH Digital Universe dataset, and dynamically fetches the latest data from myriad sources online every time it starts up.

Funded in part by NASA, OpenSpace brings the latest techniques from data visualization research to the general public. The software supports interactive presentation of dynamic data from observations, simulations, and space mission planning and operations. OpenSpace works on multiple operating systems, with an extensible architecture powering high resolution tiled displays and planetarium domes, and makes use of the latest graphic card technologies for rapid data throughput. In addition, OpenSpace enables simultaneous networked connections across the globe, creating opportunity for shared experiences among audiences worldwide. The OpenSpace project is led by the Science Visualization Group and Hayden Planetarium at AMNH in collaboration with dozens of institutions all across the globe, including top computational visualization groups at Linköping University in Sweden and University of Utah.

As noted above and below, we HIGHLY recommend that you download, install, and play with OpenSpace well before you come to attend the hackathon. You will save tons of time with setup and configuration that could otherwise be wasted during the short amount of time we have at the event.

_OpenSpace is funded in part by NASA under award No NNX16AB93A. Any opinions, findings, and conclusions or recommendations expressed in this material are those of the author(s) and do not necessarily reflect the views of the National Aeronautics and Space Administration._

_OpenSpace is also funded in part by the Knut & Alice Wallenberg Foundation in Sweden and the Swedish e-Science Research Centre._

---

## Solutions

The primary focus of this challenge is to look at the NASA Ames Stereo Pipeline (ASP) and see what can be done with it. The stereo equation with SAR data is different than for optical data and that is potentially an easy problem to fix with the Pipeline. The greater problem is that Magellan was done long before the ISIS software that gets data into the appropriate format for ASP was developed. To do things in ASP with Magellan one would need to figure out how to get the Magellan Full-Resolution Basic Image Data Record (F-BIDR) images, which are in a very strange projection and with a strange header label, into a format suitable for ASP.

[Dr. Robert Herrick](http://www2.gi.alaska.edu/~rherrick/) and his colleagues used mosaicked Magellan data, from [full-resolution radar maps a.k.a. FMAPs](https://nssdc.gsfc.nasa.gov/planetary/venusfmaps.html), which introduces its own problems. Working with the BIDRs is challenging, but maybe there is a way to get the FMAP images into ASP?

Another possible approach could be to work with the left-right, opposite look SAR data, where Dr. Herrick recommends Mutual Information as a promising technique, rather than cross-correlation, for identifying match points. Adding this as an option in ASP would be very valuable. You can refer to [his abstract on this particular approach](https://venus2016.files.wordpress.com/2016/02/venus2016_abstracts_sorted_by_author.pdf).

If the ASP can be adapted, the next step would be to generate Digital Elevation Models (DEMs) for Venus and load them into OpenSpace's globebrowsing module to visualize these data sets.

---

## Resources

* [MAGELLAN TO VENUS - NASA documentary](https://www.youtube.com/watch?v=fWbKRuKZ6MM): An awesome 4 minute video from 1990 about Magellan.

* [MAGELLAN VENUS - Western Ishtar Regio, JPL CG flyover video (1990/11/16)](https://www.youtube.com/watch?v=6UovGnPYxcs)

* [MAGELLAN VENUS - Western Eistla Regio, JPL CG flyover video (1991/03/05)](https://www.youtube.com/watch?v=AJjQr8Bknoo)

* [MAGELLAN VENUS - Alpha Regio, JPL CG flyover video (1991/05/29)](https://www.youtube.com/watch?v=AxBjIEOGDTQ)

* [Guide to Magellan Image Interpretation](https://history.nasa.gov/JPL-93-24/contents.htm): In particular [Chapter 4](https://history.nasa.gov/JPL-93-24/ch4.htm) may be especially useful, with equations relevant to radar imaging of geologic surfaces.

* [Stereo-Mapping of Planet Venus from Magellan SAR Images, A Status Report](http://www.isprs.org/proceedings/XXIX/congress/part4/795_XXIX-part4.pdf): Paper presented at the XVIIth International Society for Photogrammetry and Remote Sensing (ISPRS) Congress, Technical Commission IV: Cartographic and Data Base Applications of Photogrammetry and Machine Vision - August 2-14, 1992, Washington, D.C.

* [JPL work on F-BIDR stereo image processing](https://www.lpi.usra.edu/vexag/meetings/archive/vexag-16/presentations/Hensley-Magellan.pdf)

* [Robert Herrick's work on stereo radar topographical derivation](http://www2.gi.alaska.edu/~rherrick/stereotopo.html)

* [Fine-Scale Venusian Topography From Magellan Stereo Data (paper)](https://agupubs.onlinelibrary.wiley.com/doi/pdf/10.1029/2012EO120002)

* [The Mix of High-Resolution Imaging and Topography Needed to Answer Key Questions About the History of Venus (abstract)](http://adsabs.harvard.edu/abs/2013AGUFM.P34A..02H)

* [Scripps Institution of Oceanography, UCSD - Google Venus](https://topex.ucsd.edu/venus/index.html)

### Datasets

* [All Magellan SAR data](https://nssdc.gsfc.nasa.gov/nmc/dataset/query.action?spacecraftName=Magellan&experimentName=Synthetic+Aperture+Radar+%28SAR%29): Every SAR dataset from NASA SSDCA.

* [Magellan F-BIDR imagery](https://pds-geosciences.wustl.edu/missions/magellan/fbidr/index.htm)

* [Planetary Data Service Venus radar data archive](https://pds-geosciences.wustl.edu/missions/venus_radar/index.htm): Earth-based, polarimetric radar image data for Venus collected from 1988 onward - this data fills in all the gaps that Magellan did not capture.

---

> #### Challenge owner: [Micah Acinapura](https://github.com/amnh/HackTheSolarSystem/wiki/Micah-Acinapura)