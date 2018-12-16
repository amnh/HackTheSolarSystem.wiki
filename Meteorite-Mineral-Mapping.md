> #### Experiment With Technologies to Identify the Mineral Composition of Meteorites Pixel by Pixel

## Background

Meteorites are pieces of the solar system that have pierced the atmosphere of the Earth and survived re-entry. They can come from asteroids, meteoroids (pieces of asteroid), comets, or even from other planets or moons (natural satellites)... meteorites are basically a solid chunk from any natural object in the solar system that makes a trip through Earth's atmosphere (meteors are just flashes of light, because they burn up completely on the way down). 

![](https://www.amnh.org/var/ezflow_site/storage/images/media/amnh/images/exhibitions/permanent-exhibitions/earth-and-planetary-sciences-halls/hall-of-meteorites2/ross-hall-of-meteorites.-calder-images/a.6.-thirty-four-tons-of-iron-c-hero/1320554-2-eng-US/a.6.-thirty-four-tons-of-iron-c-hero_wideexact_2460.jpg)
_**The 30,900 kg Ahnighito meteorite in the AMNH Arthur Ross Hall of Meteorites is the largest on display in any museum.**_

Studying the composition of meteorites tells us a great deal about the solar system and its dynamical history. After the planets in our solar system formed around 4.6 billion years ago, there were a lot of "leftovers" that turned into all the other satellites, dwarf planets (like Ceres), and other small solar system bodies. Understanding the composition and distribution of elements in meteorites tells us how the rest of the solar system's composition and distribution of elements could be. And of course we learn much about planetary geology too; we get the "ground truth" from meteorites when they're actual samples that come from other worlds like Mars or our moon Luna.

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

> #### Challenge owner: [Jane Doe](https://github.com/amnh/HackTheDeep/wiki/)

[MIPAR software to try](https://www.mipar.us/news.html)

We map the abundances of 10 elements in each pixel of 2D polished slices of meteorite, producing registered stacks of element maps of those surfaces. Ebel at al. (GCA 2016, Fig 1) show R-G-B element map combinations where dark red are pyroxene MgSiO3, bright red are olivine Mg2SiO4, etc. This is like a multi-spectral analysis or multivariable discriminant (PCA?) problem of classifying pixels by element ratios. We want to identify the mineral identity (from a set of maybe 8-10) of each pixel. Our existing algorithms are not very sophisticated. Can we do better without requiring deeper information than just the maps?



Mineral phase identification in the samples
TIFF images 

Cut a little chunk off the large samples
physical preparation
mounting
polishing

Electron microprobe - image on the amnh.org website

The electron microprobe facility at AMNH houses a 5-spectrometer Cameca SX-100 that was installed in July 1996. This probe can detect and analyze elements from B to U at concentrations as low as 0.01 weight percent. Stage movement has a resolution of 0.5 µm. The Bruker energy dispersive spectrometer system is fully integrated with the Cameca quantification software. The laboratory is managed by Adrian Fiege. The electron microprobe laboratory is a joint facility shared between the Museum and Columbia University's Lamont-Doherty Earth Observatory. The AMNH seeks to hire a PhD-level staff member to manage the facility upon Dr. Fiege's departure (please see careers page at AMNH).

X-ray spectrometry

ProbeForEPMA, ProbeImage, and Cameca PeakSight software for automated data acquistion and processing.
Bruker Esprit v1.8 EDS acquisition software.

Put samples in the probe
Specialized filament that shoots a beam of electrons at the sample
The elements in the sample are excited and give off readings to the spectrometer each is 
1 micron beam is hitting a lot of atoms and getting back a 
Captures only that element 
Get out maps of the element intensities

Amount of energy changes depending on the composition - more iron, higher signal

Counts per second per nanoamp beam current SHOULD be the same

32-bit grayscale TIFF map is created
intensities don't necessarily "translate" to conditions of the electron microprobe

Conditions can change the results of the map creation
--------
Amount of time pointing the beam at that spot
Energy of the beam

Metadata of the conditions needs to be part of the input


Proprietary microprobe software outputs 8-bit or 32-bit in grayscale and it also 
Mosaics of maps that need to be stitched together when it's a larger object - with code written in IDL (interactive data language, used a lot in astro, lots of legacy code written in it for astro stuff from spacecraft)
use illustrator to 

Use "standard" to normalize the maps, NIST standards which are a metal alloy with a specific composition, use it to correlate against maps to calculate real numbers.

Combinations of maps, combine the pixels - does it fall in this range? - then it's this mineral
"What pixel is this mineral"?
image processing pixel by pixel
Give the software maps of the standards
Pick the ranges of intensities for each standard
Do calculations to convert stoichiometry to masses

element to mineral "matrix"?


get tutorials from Denton for process


round things are "chondrules" - how would you recognize it with computer vision/ML
crystals in a glass - a glass bead

User defined parameters to "filter" minerals / elements out of or into an image
Fe Ni S

ENVI GIS - good lead of software to emulate (tries to figure out which pixel is a tree, which is a house - CIA uses it)
Rasters 
Hyperspectral Raster Stack - 8 to 10 element maps, trying to look at each pixel in the stack to determine the minerality of that pixel

Principal Component Analysis (statistical)

Denton has modules written in IDL that input the data of elements/minerals