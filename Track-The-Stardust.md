> #### Automate the Segmentation of the Tracks Dust Particles Make in Aerogel

## Hackathon Findings

* tk

## Hackathon Projects

* [Star-Track](https://github.com/HackTheSolarSystem/star-track) and its [presentation](https://github.com/amnh/HackTheSolarSystem/blob/master/presentations/13_Star-Track.pptx)

## Background

[NASA's Stardust mission](https://stardust.jpl.nasa.gov/home/index.html) launched from the Earth twenty years ago on February 7th, 1999, with the primary goal of collecting dust samples from a comet and returning them to Earth for laboratory analysis. Comets are ancient bodies composed of various ices and high temperature mineral rocks from the outermost reaches of the solar system, and contain materials that existed before the formation of the solar system, preserved in their ice for billions of years. Studying comet dust samples tells us about the nature of the comet from which it came, and the early stages of solar system formation and its initial environmental conditions.

![](https://github.com/amnh/HackTheSolarSystem/blob/master/images/SC.jpg)
_**The Stardust spacecraft (left) and comet Wild 2 (right)**_

In 2006 Stardust returned its particles to Earth completing its primary mission and accomplishing and discovering much more besides - it captured particles escaping from the comet [Wild 2](https://stardust.jpl.nasa.gov/photo/wild2.html), and among them found the amino acid glycine (a pre-biotic molecule that would be a building block for life on Earth). It even caught pre-solar interstellar dust on its way to the comet, dust grains that are older than our own Sun. The cometary dust particles were captured at the extremely high velocity of 6.1 kilometers per second (six times the speed of a rifle bullet) and became embedded in tiles made of a substance called aerogel. Upon impacting the aerogel, particles were heated, partially volatilized, and disaggregated, leaving behind tracks of melted and compressed aerogel and void space in their wake (stardust explosions!).

Aerogel was first created in 1931 by Samuel Stephens Kistler, made by high temperature and pressure-critical-point drying of a gel composed of colloidal silica structural units filled with solvents. Aerogel is an extraordinary substance; it is a silicon-based solid with a porous, sponge-like foam structure in which 99.8 percent of its volume is empty space. By comparison, aerogel is 1,000 times less dense than glass, which is another silicon-based solid. It is not like conventional foams, as it has extreme microporosity on a micron scale (pores with 1/10,000th the diameter of a human hair) and individual features only a few nanometers in size, linked in a dendritic-like structure. This exotic substance has many unusual properties, such as low thermal conductivity, refractive index and sound speed.

![](https://github.com/amnh/HackTheSolarSystem/blob/master/images/d091898_13.jpg)
_**Left, crayons protected by Aerogel over a Bunsen burner; Right, the tennis racket shaped Aerogel collector for Stardust with its rows of silica gel tiles.**_

Just as a forensic pathologist would study a bullet track made inside a human body to understand what type of projectile hit it, we study the shape of the tracks made by dust particles impacting in aerogel to understand the size, composition, and "robustness" of the particles. 10 microns (a.k.a. micrometers) is considered a "big" grain, and large non-volatile grains will make "carrot" shapes; whereas volatile, explosive particles will leave tracks shaped like "turnips".

### The Challenge

The process of analyzing tracks involves the use of a laser scanning confocal microscope (LSCM) and synchotron X-ray fluorescence (SXRF). The objective is to locate grains from of Comet 81P/Wild 2 embedded in the silica aerogel and characterize them in situ. These non-destructive methods are used to determine the mineralogy of Stardust grains and constrain their original properties (prior to collection) in order to identify those that warrant further investigation.

![](https://github.com/amnh/HackTheSolarSystem/blob/master/images/imaging.png)
_**Above, a laser scan of a track; Below, the synchotron X-ray fluorescence of the track, showing Iron "debris".**_

The LSCM images tracks and particles in 3D at high spatial resolution, looking at light reflected back by the shape of the track. By measuring characteristics such as track volume, entry hole size, and cross-sectional profiles, we reconstruct the original impactor size and volume of volatilized material. The SXRF has a 2 micron spot and shows the "debris" left behind by the particle's impact and its "scraping" along the track. It primarily shows calcium and heavier elements, like rare earths and titanium. The laser scans, in conjunction with synchrotron-based X-ray fluorescence maps of the material within the track, allow us to estimate hypervelocity particle ablation rates. 

Ultimately, we want to reverse model these hypervelocity impacts to uncover the size, shape, porosity, and chemical composition of the stardust impactors when they were whole. Our goal is to understand the geometry of the process of making tracks in aerogel in order to understand the properties of the comet material. We want to segment the tracks so we can determine their cross-sectional area with depth in aerogel. Greenberg et al. (MaPS 2012, Fig 1) did segmentation by hand. 


---

## Solutions

![](https://github.com/amnh/HackTheSolarSystem/blob/master/images/manual.png)
_**An example of manual segmentation of a track.**_

Previously, we have manually segmented tracks to measure their cross-sectional area with depth. However, this method is tedious and the contrast between aerogel (99% air) and the surrounding air is minimal, which is a bit of a grayscale image analysis problem. Ideally, there would be an automated method to segment tracks accurately, so the physical characteristics of the tracks may be measured. Silica aerogel has an isotropic fractal structure; if we can better understand the process of impact in aerogel, it could improve our chances of understanding the stardust material. We want to find all the grains that are interesting, so automating the measurement process and isolating and analyzing interesting features among the measurements could benefit us greatly.

Some possible solutions might be:

* _**Automated segmentation.**_ Can we use machine learning and/or computer vision to automate segmenting a track? Automating one track of course will allow us to automate all of them.

* _**A segmentation tool.**_ Maybe an Adobe illustrator like tool that could "auto-detect" curves and then allow us to fit them and annotate them more quickly?

* _**Anything else you can think of!**_ Are there other tools or algorithms for edge detection, curve fitting, or other 3D graphics processing that we aren't aware of that could help determine these volumes?

---

## Resources

All files that are not too large for GitHub can be found in [this challenge's challenge directory](https://github.com/amnh/HackTheSolarSystem/tree/master/challenges/track_the_stardust). See below for links to larger files and other external resources.

* [Google Drive link for large files](https://drive.google.com/drive/folders/1VHj5-7HeE_KKhFGNFokNULOM3kMGPej7?usp=sharing): This link contains all files related to this challenge that are too large for GitHub.

* [ISALE](https://isale-code.github.io/) - physics simulation code for modeling impacts

---

> #### Challenge owner: [**Kim Fendrich**](https://github.com/amnh/HackTheSolarSystem/wiki/Kim-Fendrich)