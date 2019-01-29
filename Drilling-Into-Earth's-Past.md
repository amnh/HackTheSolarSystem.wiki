> #### Experiment With Technologies to Identify the Mineral Composition of Earth's Crust and Mantle Pixel by Pixel.

## Background

_**Please note: Aspects of this challenge overlap with the [Meteorite Mineral Mapping](https://github.com/amnh/HackTheSolarSystem/wiki/Meteorite-Mineral-Mapping) challenge. Teams working on either challenge may wish to collaborate or share ideas with one another as they pursue their solutions.**_

The study of the terrestrial geology of the Earth (our home in the solar system) is critical for improving our understanding of how geological processes on other planets might work. In particular, [Mars](https://en.wikipedia.org/wiki/Tectonics_of_Mars) may have had active plate tectonics (the process that controls the structure and properties of a planet's or dwarf planet's or natural satellite's outermost layer, its crust, as it moves across its mantle) in its long ago past, and Jupiter's moon [Europa](https://en.wikipedia.org/wiki/Europa_(moon)) may be experiencing [subduction](https://en.wikipedia.org/wiki/Subduction), where one tectonic plate slides beneath another.

The crust and upper mantle of a planet is referred to as its lithosphere, and the Earth's lithosphere has seven or eight major plates, and many minor plates. Interactions between the plates can cause earthquakes, volcanism, mountain formation, or oceanic trench formation along their faults (the boundaries between plates). At the points on Earth where subduction occurs, the portion of the crust moving beneath the other plate is always oceanic while the other may or may not be oceanic, and these areas experience a high rate of earthquakes and volcanism. Of course it would be difficult to study active subduction zones in the depths of an ocean or below actively volcanic areas - but this is where [ophiolites](https://en.wikipedia.org/wiki/Ophiolite) come in! An ophiolite is a section of lithosphere which has been uplifted above sea level and exposed on top of other crustal rocks. Essentially, an ancient ocean floor is raised to the surface, and effectively gives us a window that views directly into Earth's past with geology that we can analyze.

### Drilling the [Semail Ophiolite](https://en.wikipedia.org/wiki/Semail_Ophiolite)

Located in Oman, the Semail Ophiolite covers an area of about 100,000 km<sup>2</sup>, and began to form somewhere around 90 million years ago during the Late Cretaceous period. This was ancient oceanic floor, in a time when plesiosaurs were still roaming the oceans! This geological wonder is one of the best places on Earth to get a better handle on what happens when portions of the crust interact with ocean, as it allows us to access complete cross-sections of sea floor.

The [Oman Drilling Project](https://www.omandrilling.ac.uk/about) is an enormous international scientific research project comprised of 166 scientists representing 30 countries from 5 continents.

The Oman DP will address long-standing unresolved questions regarding formation of oceanic lithosphere at mid-ocean ridges, hydrothermal alteration of the sea floor and subsequent mass transfer between the crust and the oceans and recycling of volatile elements in subduction zones

Core from the Oman ophiolite were split longitudinally, and the entire 3.2 km length by XX cm width of core surface-scanned for infrared spectra on every pixel (a big IR map). Standard spectra on known minerals exist. It is desired to identify each pixel with a mineral identity. Some minerals cannot occur with other minerals. Groups of minerals will likely appear in the same small region of core, to the exclusion of other minerals. Small regions of IR maps have been analyzed manually. Can machine learning be applied to the entire 3.2 km of core? 
Terrestrial geology


3.2 km
250 microns

a few billion spectra from the core - measuring reflectance of the light
diff materials reflect differently

similar instruments that imaged ceres vesta

samples taken for xray diffraction

	can we feed in data for xray diffraction, feature matching?
	pure minerals
	want to find rare phases, may not expect them to be there
	libraries do not contain every mineral in the cores

4000 core sections

31TB of raw data - IR spectra - 700~ wavelengths
2 separate detectors, 2 diff sets of wavelengths



automatic detection of veins

.IMG

3D image cubes, x and y 

NB - IDL programming language
python tools that deal with IMT

![](image)

---

## Solutions

We are wondering if it is possible to use computer vision and machine learning driver image analysis to collect data from the billions of scans of IR spectra. Three useful datasets would be:

1. **HOW MANY SEGMENTS ARE THERE IN THE THORAX OF EACH SPECIMEN?** The exoskeleton 

2. **WHICH SEGMENTS HAVE MACRO-SPINES?** For example, 

3. **WHAT ARE THE LENGTHS OF THE DIFFERENT REGIONS?** As trilobites grew.

Some possible solutions might be:

* _**A trainable computer vision system.**_ A system that.

* _**A database of existing characteristics.**_ Many of the e.

* _**A crowdsourcing system that makes it easier to c.

* _**Anything else you can think of!**_

---

## Resources
_**Be sure to check the [Online Resources and Data Sets page](https://github.com/amnh/HackTheSolarSystem/wiki/Online-Resources-And-Data-Sets) to see if there might be any general purpose code or utilities you might use. What other computer vision resources are you familiar with that you could utilize? We'd love to learn about them!**_

* [Oman Drilling Project Website](http://www.omandrilling.ac.uk/): .
* 

_**SPECIAL NOTE ABOUT DATA: All data for this challenge is located on a hard drive on site at the hackathon. This data is considered unpublished and must not be taken offsite or remain on outside systems after the completion of the hackathon, per the agreement all participants sign and in line with the Code of Conduct for this event.**_

---

> #### Challenge owner: [Rebecca Greenberger](https://github.com/amnh/HackTheSolarSystem/wiki/Rebecca-Greenberger)