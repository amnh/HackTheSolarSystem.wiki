> #### Automate the Segmentation of the Tracks Dust Particles Make in Aerogel

## Background

_**Please note: This is a RAM heavy challenge and may require hardware with 24GB or more RAM.**_

[NASA's Stardust mission](https://stardust.jpl.nasa.gov/home/index.html) launched from the Earth twenty years ago on February 7th, 1999, with the primary goal of collecting dust samples from a comet and returning them to Earth for laboratory analysis. Comets are ancient bodies composed of various ices and high temperature mineral rocks from the outermost reaches of the solar system, and contain materials that existed before the formation of the solar system, preserved in their ice for billions of years. Studying comet dust samples tells us about the nature of the comet from which it came, and the early stages of solar system formation and its initial environmental conditions.

![](https://github.com/amnh/HackTheSolarSystem/blob/master/images/SC.jpg)
_**The Stardust spacecraft (left) and comet Wild 2 (right)**_

In 2006 Stardust returned its particles to Earth completing its primary mission and accomplishing and discovering much more besides - it captured particles escaping from the comet [Wild 2](https://stardust.jpl.nasa.gov/photo/wild2.html), and among them found the amino acid glycine (a pre-biotic molecule that would be a building block for life on Earth). It even caught pre-solar interstellar dust on its way to the comet, dust grains that are older than our own Sun. The cometary dust particles were captured at the extremely high velocity of 6.1 kilometers per second (six times the speed of a rifle bullet) and became embedded in tiles made of a substance called aerogel. Upon impacting the aerogel, particles were heated, partially volatilized, and disaggregated, leaving behind tracks of melted and compressed aerogel and void space in their wake (stardust explosions!).

Aerogel was first created in 1931 by Samuel Stephens Kistler, made by high temperature and pressure-critical-point drying of a gel composed of colloidal silica structural units filled with solvents. Aerogel is an extraordinary substance; it is a silicon-based solid with a porous, sponge-like foam structure in which 99.8 percent of its volume is empty space. By comparison, aerogel is 1,000 times less dense than glass, which is another silicon-based solid. It is not like conventional foams, as it has extreme microporosity on a micron scale (pores with 1/10,000th the diameter of a human hair) and individual features only a few nanometers in size, linked in a dendritic-like structure. This exotic substance has many unusual properties, such as low thermal conductivity, refractive index and sound speed.

![](https://github.com/amnh/HackTheSolarSystem/blob/master/images/d091898_13.jpg)
_**Left, crayons protected by Aerogel over a Bunsen burner; Right, the tennis racket shaped Aerogel collector for Stardust with its rows of silica gel tiles.**_

Just as a forensic pathologist would study a bullet track made inside a human body to understand what type of projectile hit it, we study the shape of the tracks made by dust particles impacting in aerogel to understand the size, composition, and "robustness" of the particles. 10 microns (a.k.a. micrometers) is considered a "big" grain, and large non-volatile grains will make "carrot" shapes; whereas volatile, explosive particles will leave tracks shaped like "turnips".

### The Challenge

We have imaged individual tracks and particles in 3D at high spatial resolution using a laser scanning confocal microscope (LSCM). We want to segment the tracks so we can know their cross-sectional area with depth in aerogel. With chemical maps of particle distribution (synchrotron XRF), we could use this data to reconstruct the original properties of the impacting grains, by reverse modeling the hypervelocity impacts. Greenberg et al. (MaPS 2012, Fig 1) did segmentation by hand. The contrast between aerogel (99% air) and air is small! This is a grayscale image analysis problem. Can we segment a track? Twenty tracks?

 We have imaged tracks and particles in 3D at high spatial resolution using a laser scanning confocal microscope (LSCM). By measuring characteristics such as track volume, entry hole size, and cross-sectional profiles, we have been able to reconstruct the original impactor size and volume of volatilized material. These results, in conjunction with synchrotron-based X-ray fluorescence maps of the material within the track, allow us to estimate hypervelocity particle ablation rates as well. Ultimately, we would like to reverse model these hypervelocity impacts to uncover the size, shape, porosity, and chemical composition of whole Stardust impactors. 

 involves the use of a confocal microscope and custom attached Raman spectrometer to analyze samples of Comet 81P/Wild 2 that were returned to Earth via the NASA Stardust mission. The objective is to locate grains embedded in silica aerogel (the capture medium) and characterize them in situ. These non-destructive methods are used to determine the mineralogy of Stardust grains and constrain their original properties (prior to collection) in order to identify those that warrant further investigation.

Confocal (laser) scan looks at light reflected back by the shape of the track

Synchotron X-ray fluorescence (SXRF, 2 micron spot, can only do calcium and things heavier, rare earth, titanium) shows the "debris" left behind by the particle's impact and "scraping" along the track.

![](https://github.com/amnh/HackTheDeep/blob/master/images/image.png)
_**This is the caption for the image linked above**_

---

## Solutions

Previously, we have manually segmented tracks to measure their cross-sectional area with depth. However, this method is tedious and the contrast between Aerogel (99% air) and the surrounding air is minimal, which is a grayscale image analysis problem. Ideally, there would be an automated method to segment tracks accurately, so the physical characteristics of the tracks may be measured.

Mapping tracks - Particles are a product of the comet and a 6 kilometer per second impact with silica aerogel with isotropic fractal structure (check nasa for more info) understanding the process of impact is important for understanding material. Want to find grains that are interesting - map them in 3D in high resolution

Our goal is to understand the geometry of the process of making tracks in aerogel in order to understand the properties of the comet material.

Some possible solutions might be:

* _**A solution involving a thing.**_ What's the best way to make this thing?

* _**Anything else you can think of!**_

---

## Resources

All files that are not too large for GitHub can be found in [this challenge's challenge directory](https://github.com/amnh/HackTheSolarSystem/tree/master/challenges/track_the_stardust). See below for links to larger files and other external resources.

* [Google Drive link for large files](https://drive.google.com/drive/folders/1VHj5-7HeE_KKhFGNFokNULOM3kMGPej7?usp=sharing): This link contains all files too large for GitHub.
* ISALE - impact modeling code, Denton knows the writers of the code
* Brandon Johnson
* Melting point of silica aerogel? (temperatures can be very different) Compression of silica aerogel?
* Equation state of aerogel
* SERVI?
---

> #### Challenge owner: [**Kim Fendrich**](https://github.com/amnh/HackTheSolarSystem/wiki/Kim-Fendrich)