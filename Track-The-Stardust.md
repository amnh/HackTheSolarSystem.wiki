> #### Automate the Segmentation of the Tracks Dust Particles Make in Aerogel

## Background

_**Please note: This is a RAM heavy challenge and may require hardware with 24GB or more RAM.**_

[NASA's Stardust mission](https://stardust.jpl.nasa.gov/home/index.html) launched from the Earth twenty years ago on February 7th, 1999, with the primary goal of collecting samples of a comet and returning them to Earth for laboratory analysis. Comets are ancient bodies of frozen water ice and rocks from the outermost reaches of the solar system, and contain materials that existed before the formation of the solar system, preserved in their ice for billions of years. 

![](https://github.com/amnh/HackTheSolarSystem/blob/master/images/SC.png)
_**The Stardust spacecraft (left) and comet Wild 2 (right)**_

Stardust completed its primary mission and accomplished and discovered much more besides - it captured particles escaping from the comet [81P/Wild 2](https://stardust.jpl.nasa.gov/photo/wild2.html), and among them found the amino acid glycine (a pre-biotic molecule that would be a building block for life on Earth). It even caught pre-solar dust that formed around other stars, grains that are older that our own Sun.

The cometary dust particles were captured at the extremely high velocity of 6.1 kilometers per second (six times the speed of a rifle bullet) and became embedded in tiles made of a substance called aerogel. Upon impacting the aerogel, particles were heated, partially volatilized, and disaggregated, leaving behind tracks of melted and compressed aerogel and void space in their wake. Track morphology provides insight into the original properties of the impactor.

silica aerogel tiles. 

We have imaged individual tracks and particles in 3D at high spatial resolution using a laser scanning confocal microscope (LSCM). We want to segment the tracks so we can know their cross-sectional area with depth in aerogel. With chemical maps of particle distribution (synchrotron XRF), we could use this data to reconstruct the original properties of the impacting grains, by reverse modeling the hypervelocity impacts. Greenberg et al. (MaPS 2012, Fig 1) did segmentation by hand. The contrast between aerogel (99% air) and air is small! This is a grayscale image analysis problem. Can we segment a track? Twenty tracks?

 involves the use of a confocal microscope and custom attached Raman spectrometer to analyze samples of Comet 81P/Wild 2 that were returned to Earth via the NASA Stardust mission. The objective is to locate grains embedded in silica aerogel (the capture medium) and characterize them in situ. These non-destructive methods are used to determine the mineralogy of Stardust grains and constrain their original properties (prior to collection) in order to identify those that warrant further investigation.

In 2006, NASA’s Stardust mission returned a capsule to Earth with particles
Cometary particles were collected by impact into low-density silica aerogel at a relative velocity of 6.1 km/s. 

 We have imaged tracks and particles in 3D at high spatial resolution using a laser scanning confocal microscope (LSCM). By measuring characteristics such as track volume, entry hole size, and cross-sectional profiles, we have been able to reconstruct the original impactor size and volume of volatilized material. These results, in conjunction with synchrotron-based X-ray fluorescence maps of the material within the track, allow us to estimate hypervelocity particle ablation rates as well. Ultimately, we would like to reverse model these hypervelocity impacts to uncover the size, shape, porosity, and chemical composition of whole Stardust impactors. 

Looking at comet dust samples tells us about the nature of the comet from which it came
early stages of solar system formation
environmental conditions


![](https://github.com/amnh/HackTheDeep/blob/master/images/image.png)
_**This is the caption for the image linked above**_

---

## Solutions

Previously, we have manually segmented tracks to measure their cross-sectional area with depth. However, this method is tedious and the contrast between aerogel (99% air) and the surrounding air is minimal, which is a grayscale image analysis problem. Ideally, there would be an automated method to segment tracks accurately, so the physical characteristics of the tracks may be measured.

Some possible solutions might be:

* _**A solution involving a thing.**_ What's the best way to make this thing?

* _**Anything else you can think of!**_

---

## Resources

* [A Link To A Resource](https://www.amnh.org/): This is a valuable resource.

---

> #### Challenge owner: [**Kim Fendrich**](https://github.com/amnh/HackTheSolarSystem/wiki/Kim-Fendrich)



Some are like "turnips" (volatile, explosive particles) and some are like "carrots"

comets are composed of a mixture of high temperature minerals and ices of things - surprising, indicated on a large scale of materials or high temperature processes further out from the solar system than we've seen

Mapping tracks 
Particles are a product of the comet and a 6 kilometer per second impact with silica aerogel with isotropic fractal structure (check nasa for more info) understanding the process of impact is important for understanding material. Want to find grains that are interesting - map them in 3D in high resolution

Compare the track to the structure of the material

Confocal (laser) scan looks at light reflected back by the shape of the track

Synchotron X-ray fluorescence (SXRF, 2 micron spot, can only do calcium and things heavier, rare earth, titanium) shows the "debris" left behind by the particle's impact and "scraping" along the track.

ISALE - impact modeling code, Denton knows the writers of the code
Equation state of aerogel
Brandon Johnson


Track shape indicates "robustness" of particles
10 microns is a "big" grain

Melting point of silica aerogel? (temperatures can be very different) Compression of silica aerogel?

Goal: we want to know the geometry of the process in order to understand the properties of the comet material.

SERVI?