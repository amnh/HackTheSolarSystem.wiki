> #### Experiment With Technologies to Identify the Mineral Composition of Meteorites Pixel by Pixel

## Background

Meteorites are pieces of the solar system that have impacted into another object in the solar system. They can come from asteroids, meteoroids (pieces of asteroid), comets, or even from other planets or moons (natural satellites)... terrestrial meteorites are just a solid chunk from any natural object in the solar system that survives atmospheric entry and lands on the Earth (meteors are just flashes of light, because they burn up completely on the way down).

![](https://www.amnh.org/var/ezflow_site/storage/images/media/amnh/images/exhibitions/permanent-exhibitions/earth-and-planetary-sciences-halls/hall-of-meteorites2/ross-hall-of-meteorites.-calder-images/a.6.-thirty-four-tons-of-iron-c-hero/1320554-2-eng-US/a.6.-thirty-four-tons-of-iron-c-hero_wideexact_2460.jpg)
_**The 30,900 kg Ahnighito meteorite in the AMNH Arthur Ross Hall of Meteorites is the largest on display in any museum.**_

Studying the composition of meteorites tells us a great deal about the solar system and its dynamical history. After the planets in our solar system formed around 4.6 billion years ago, there were a lot of "leftovers" that turned into all the other satellites, dwarf planets (like Ceres), and other small solar system bodies. Understanding the composition and distribution of minerals in meteorites tells us what the rest of the solar system's composition and distribution of minerals and elements could be. And of course we learn much about planetary geology too; we get the "ground truth" from meteorites when they're actual samples that come from other worlds like Mars or our moon Luna.

To analyze meteorites, we first cut a little chunk from a large sample, mount it, polish it, and place it in the probe. Next a tool called an electron microprobe (EMP) fires cathode rays (a beam of electrons) from a specialized filament toward the prepared sample. When the beam hits the sample, it scatters its electrons and the instability causes X-ray level photons to be emitted at a characteristic frequency.  The size and current density of the electron beam determines the trade-off between resolution and scan time and/or analysis time. X-ray spectrometry

Electron microprobe - image on the amnh.org website

Amount of energy changes depending on the composition - more iron, higher signal
1 micron beam is hitting a lot of atoms and getting back a lot of signal
Captures only one element 
Get out maps of the element intensities

A NIST "standard", which is a metal alloy with a specific composition, is used to normalize maps and correlate against them to calculate real numbers for the composition of the sample.

The electron microprobe facility at AMNH houses a 5-spectrometer Cameca SX-100 that was installed in July 1996. This probe can detect and analyze elements from B to U at concentrations as low as 0.01 weight percent. Stage movement has a resolution of 0.5 µm. The Bruker energy dispersive spectrometer system is fully integrated with the Cameca quantification software. The laboratory is managed by Adrian Fiege. The electron microprobe laboratory is a joint facility shared between the Museum and Columbia University's Lamont-Doherty Earth Observatory. The AMNH seeks to hire a PhD-level staff member to manage the facility upon Dr. Fiege's departure (please see careers page at AMNH).

Mineral phase identification in the samples
TIFF images 

Counts per second per nanoamp beam current SHOULD be the same
---

## Solutions

We map the abundances of 10 elements in each pixel of 2D polished slices of meteorite, producing registered stacks of element maps of those surfaces. Ebel at al. (GCA 2016, Fig 1) show R-G-B element map combinations where dark red are pyroxene MgSiO3, bright red are olivine Mg2SiO4, etc. This is like a multi-spectral analysis or multivariable discriminant (PCA?) problem of classifying pixels by element ratios. We want to identify the mineral identity (from a set of maybe 8-10) of each pixel. Our existing algorithms are not very sophisticated. Can we do better without requiring deeper information than just the maps?

Principal Component Analysis (statistical)

Rasters 

Hyperspectral Raster Stack - 8 to 10 element maps, trying to look at each pixel in the stack to determine the minerality of that pixel

Some possible solutions might be:

* _**A solution involving a thing.**_ What's the best way to make this thing?

* _**Anything else you can think of!**_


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

Combinations of maps, combine the pixels - does it fall in this range? - then it's this mineral
"What pixel is this mineral"?
image processing pixel by pixel
Give the software maps of the standards
Pick the ranges of intensities for each standard
Do calculations to convert stoichiometry to masses

element to mineral "matrix"?

User defined parameters to "filter" minerals / elements out of or into an image
Fe Ni S


---

## Resources

* [A Link To A Resource](https://www.amnh.org/): This is a valuable resource.

* ProbeForEPMA, ProbeImage, and Cameca PeakSight software for automated data acquistion and processing.
Bruker Esprit v1.8 EDS acquisition software.

* [MIPAR software to try](https://www.mipar.us/news.html)

* ENVI GIS - good lead of software to emulate (tries to figure out which pixel is a tree, which is a house - CIA uses it)

* get tutorials from Denton for process

* Denton has modules written in IDL that input the data of elements/minerals
---

> #### Challenge owners: [**Marina Gemma**](https://github.com/amnh/HackTheSolarSystem/wiki/Marina-Gemma) and [**Samuel Alpert**](https://github.com/amnh/HackTheSolarSystem/wiki/Samuel-Alpert)