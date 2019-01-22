> #### Experiment With Technologies to Identify the Mineral Composition of Earth's Crust and Mantle Pixel by Pixel.

## Background

_**Please note: Aspects of this challenge overlap with the [Meteorite Mineral Mapping](https://github.com/amnh/HackTheSolarSystem/wiki/Meteorite-Mineral-Mapping) challenge. Teams working on either challenge may wish to collaborate or share ideas with one another as they pursue their solutions.**_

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


get a better handle on what happens when portions of the crust interact with ocean
elements - this was ocean floor

90 million years ago - ophiolite/ocean crust - Cretaceous

automatic detection of veins


.IMG

3D image cubes, x and y 

NB - IDL programming language
python tools that deal with IMT

![](image)

---

## Solutions

We are wondering if it is possible to use computer vision and image analysis to collect data related to all of this crazy diversity from images of trilobites. The museum has an extensive amount of content regarding trilobites, including a great deal of imagery. Three useful datasets would be:

1. **HOW MANY SEGMENTS ARE THERE IN THE THORAX OF EACH SPECIMEN?** The exoskeleton is divided into three regions from the front to the back: the cephalon (head), the thorax (middle region made up of many elongate articulated segments), and the pygidium (the tail). Segments were added to the thorax during growth until they reached a point where no more segments were added. The final number of segments varied among species. Note that sometimes it is difficult to tell when the thorax ends and the pygidium begins because the pygidium is made up of fused segments. It would be useful to also know how certain the segment count for any particular image is.

2. **WHICH SEGMENTS HAVE MACRO-SPINES?** For example, some species have large spines extending from one of the segments, and it appears (anecdotally) that the spine is usually attached to the third segment. How frequent is this really? Are there other segments that have them and how frequent are those? Are the species that are similar in this respect closely related (e.g., in the same order)? We might be able to use this information to learn more about developmental constraints on growth in trilobites.

3. **WHAT ARE THE LENGTHS OF THE DIFFERENT REGIONS?** As trilobites grew, each region grew at different rates. Because of this variation, the relative lengths of different parts changed over development. We have developed models that describe this growth, and by tinkering with the input and growth rate parameters, we can make trilobites of different size and different relative proportions. Now we need to collect empirical data. You'll notice that a lot of images do not have scale bars--unfortunate but not fatal! We do have coarse estimates of their overall length and we can use this to convert the lengths in pixels into lengths in mm. RELATIVE LENGTHS WOULD ALSO BE JUST FINE.

Some possible solutions might be:

* _**A trainable computer vision system.**_ A system that could make guesses at which order a trilobite belongs to, or that can collect any of the previously mentioned "useful datasets" above. A human should be able to view the systems results and provide correction and training input to make the system better.

* _**A database of existing characteristics.**_ Many of the online images and resources available on trilobites already have some of this data--or at least taxonomic and locality information--and it would be great to aggregate it into a central database. Preserving the sources of any data you scrape and collect is critical for citation purposes, so please be sure to build in the ability to preserve the identity (institution, investigator names) and location (URL and/or query against a database) of the original data source.

* _**A crowdsourcing system that makes it easier to collect observations from images.**_ If the utilization of computer vision isn't practical or implementable, a crowdsourcing system that allows individuals to accurately create data and metadata about trilobites would be a viable option.

* _**Anything else you can think of!**_

---

## Resources
_**Be sure to check the [Online Resources and Data Sets page](https://github.com/amnh/HackTheDeep/wiki/Online-Resources-And-Data-Sets) to see if there might be any general purpose code or utilities you might use. What other computer vision resources are you familiar with that you could utilize? We'd love to learn about them!**_

* [AMNH Trilobite Website](https://www.amnh.org/our-research/paleontology/paleontology-faq/trilobite-website): A comprehensive resource containing information about the classification, time periods, localities, and other content and data related to trilobites.
* [AMNH Master Gallery of Trilobites A-C](https://www.amnh.org/our-research/paleontology/paleontology-faq/trilobite-website/gallery-of-trilobites/master-gallery-of-all-website-trilobites-a-c)
* [AMNH Master Gallery of Trilobites D-I](https://www.amnh.org/our-research/paleontology/paleontology-faq/trilobite-website/gallery-of-trilobites/master-gallery-of-all-website-trilobites-d-i)
* [AMNH Master Gallery of Trilobites J-P](https://www.amnh.org/our-research/paleontology/paleontology-faq/trilobite-website/gallery-of-trilobites/master-gallery-of-all-website-trilobites-j-p)
* [AMNH Master Gallery of Trilobites Q-Z](https://www.amnh.org/our-research/paleontology/paleontology-faq/trilobite-website/gallery-of-trilobites/master-gallery-of-all-website-trilobites-q-z)
* [AMNH Trilobite images folder](https://www.amnh.org/our-research/paleontology/paleontology-faq/trilobite-website/trilobites-dl/trilobite-images-folder): This image folder contains 840+ images of trilobites with text denoting their species.

_**SPECIAL NOTE ABOUT IMAGERY RIGHTS: All trilobite image content is copyrighted by several parties and is not to be modified or redistributed, and all local copies on your systems must be removed after the hackathon is over. This challenge is only to create data and metadata about the images, not to be used for any other purpose.**_

---

> #### Challenge owner: [Melanie Hopkins](https://github.com/amnh/HackTheDeep/wiki/Melanie-Hopkins)