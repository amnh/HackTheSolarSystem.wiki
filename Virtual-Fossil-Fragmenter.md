> #### Use Computer Vision and 3D Modeling to Identify Fossil Fragments of Mollusk Shells and Trilobites

### Hackathon Findings

## Hackathon Projects

* [Fossil Fragmenter](https://github.com/HackTheDeep/virtual-fossil-fragmenter) by [Frag Rockers](https://github.com/orgs/HackTheDeep/teams/frag-rockers) and their [presentation](https://github.com/amnh/HackTheDeep/blob/master/presentations/16%20Frag%20Rockers.pptx)

## Background

_**You can read more about trilobites in the [Trilobite Bits](https://github.com/amnh/HackTheDeep/wiki/Trilobite-Bits) challenge**_

Large collections of marine fossils from ancient seabeds can be found in deposits of limestone, and often the specimens within have been broken into fragments. If rock deposit is unlithified or only partially lithified (= the grains are not strongly cemented together), the fossils can be sieved out of the deposit.  In other cases, it is sometimes possible to use an acidic preparation to dissolve the rock surrounding the fossils, leaving behind a variety of fossil pieces from as many as a dozen or more different taxa. These collections are a great "snapshot" of the ancient marine ecosystem, showing which taxa could be found together in the same locality.

![](https://github.com/amnh/HackTheDeep/blob/master/images/Limestone_etched_section_KopeFm_new.jpg)
_**Examples of small fossils in limestone.**_

But with fragments, it can be difficult to determine if each came from a unique individual or if each individual is represented by many parts. It next becomes a painstaking process to pick through all the fragments to not only identify which taxa are present in the sample, but to determine how many individual specimens from a particular taxon there are. Luckily, because of unique features in the form and structure (morphology) of some of these taxa, we can estimate the abundances of some different taxa from fragmented collections. For example, each _Lirobittium rugatum_ has one [aperture](https://en.wikipedia.org/wiki/Aperture_(mollusc)) and each [_Cyclocardia occidentalis_](https://research.nhm.org/ip/cyclocardia-occidentalis/) has one [umbo](https://en.wikipedia.org/wiki/Umbo_(bivalve)). Therefore if we only count the specimens with apertures or umbos, we know the sample includes only unique individuals.

(Note that each _Cyclocardia_ individual had two shells that were mirror images of each other--thus each individual technically could have contributed two specimens to the collection. Because of this researchers sometimes consider dividing the number of specimens with umbos by 2 when comparing abundances, especially if there are many specimens of the same size.  But either way we still need to know the number of specimens with umbos!)

**Another idea for solving the "how many individuals vs how many fragments?" problem might be to ask "what percentage of the complete specimen does this fragment represent?" Then we could count the number of individuals in the collection as the number of fragments that are (say) 75% complete.**

![](https://github.com/amnh/HackTheDeep/blob/master/images/fossils.jpg)
_**An AMNH collection of fossil fragments from a single rock sample.**_

---

## Solutions

We want to identify these fragmented pieces of mollusk shells and trilobite exoskeleon. The theory is that we could take a 3D model of an organism, programmatically/algorithmically "shatter" the model into pieces, then render and randomly rotate the shattered pieces to generate a training set of images that could possibly identify the fragment using computer vision.

![](https://github.com/amnh/HackTheDeep/blob/master/images/Cryptolithus_lorettensis.jpg)
_**Complete fossil exoskeleton of the trilobite Cryptolithus (here Cryptolithus lorettensis), order Asaphida**_

We see these as the solutions to this challenge, in order of increasing difficulty:

* A solution that recognizes that every fragment on a control image belongs to one taxon

* A solution that recognizes that there are different fragments on a group image with several taxa
 
* A solution that correctly recognizes ALL the different taxa on a group image

* A solution that can identify which region of an individual taxa a fragment comes from

* A solution that can determine what percentage of the complete specimen a particular fragment represents (count the number of individuals in a collection as the number of fragments that are, for example 75% complete)
 
* A solution that can detect unique characteristics of individual fragments (umbo, aperture) and return a count of those individuals

**Subproject 1:**
**400-million-year-old trilobites**

![](https://github.com/amnh/HackTheDeep/blob/master/images/crypto.gif)
_**Fragments of trilobite species Cryptolithus cephala (here Cryptolithus tesselatus) in two control images on a 1cm grid**_

**What is provided:**

* 3D models of _Cryptolithus tesselatus_ 1) [cephalon (head)](http://www.morphosource.com/Detail/SpecimenDetail/Show/specimen_id/10276), 2) [thorax](http://www.morphosource.com/Detail/SpecimenDetail/Show/specimen_id/10277), 3) [pygidium (tail)](http://www.morphosource.com/Detail/SpecimenDetail/Show/specimen_id/10278). See schematic of trilobite exoskeleton [here](https://github.com/amnh/HackTheDeep/wiki/Trilobite-Bits) 

* [Set of images](https://github.com/amnh/HackTheDeep/tree/master/challenges/Virtual_Fossil_Fragmenter) of just one of the three parts, different orientations, different degrees of fragmentation

* [Set of images](https://github.com/amnh/HackTheDeep/tree/master/challenges/Virtual_Fossil_Fragmenter) of known mix of specimens including all _Cryptolithus tesselatus_ parts, different orientations, different degrees of fragmentation

**WHAT PROPORTION OF FRAGMENTS CAN BE IDENTIFIED AS _CRYPTOLITHUS_?**

**Subproject 2:**
**2-million-year-old mollusk communities**

**What is provided:**

* 3D models of 1) [_Lirobittium rugatum_ (gastropod)](http://www.morphosource.com/Detail/SpecimenDetail/Show/specimen_id/10275), 2) [_Cyclocardia occidentalis_ (bivalve)](http://www.morphosource.com/Detail/SpecimenDetail/Show/specimen_id/10245).

* [Set of images](https://github.com/amnh/HackTheDeep/tree/master/challenges/Virtual_Fossil_Fragmenter) of just specimens of _Lirobittium rugatum_, different orientations, different degrees of fragmentation

* [Set of images](https://github.com/amnh/HackTheDeep/tree/master/challenges/Virtual_Fossil_Fragmenter) of just specimens of _Cyclocardia occidentalis_, different orientations, different degrees of fragmentation

* [Set of images](https://github.com/amnh/HackTheDeep/tree/master/challenges/Virtual_Fossil_Fragmenter) of known mix of specimens including _Lirobittium rugatum_ and _Cyclocardia occidentalis_, different orientations, different degrees of fragmentation

**HOW MANY OF THE FRAGMENTS ARE IDENTIFIABLE AS _LIROBITTIUM_ OR _CYCLOCARDIA_?**

**HOW MANY OF THE FRAGMENTS INCLUDE THE APERTURE (FOR _LIROBITTIUM_) OR THE UMBO (FOR _CYCLOCARDIA_)?**

_All images are copyrighted by the American Museum of Natural History and are available for use during the Hackathon only. Permission for other (non-commercial) uses of the images may be available on request._

---

## Resources

**Libraries using booleans to split things into fragments**
* [CSG.js](http://evanw.github.io/csg.js/docs/): Constructive Solid Geometry (CSG) JavaScript library
* [Cork](https://github.com/gilbo/cork): Cork is designed to support Boolean operations between triangle meshes (C++)

**Volumetric manipulation**
* [OpenVDB](http://www.openvdb.org/): OpenVDB is an Academy Award-winning C++ library comprising a hierarchical data structure and a suite of tools for the efficient manipulation of sparse, time-varying, volumetric data discretized on three-dimensional grids.

**Image segmentation**
* [Mathworks Segmentation methods in image processing and analysis](https://www.mathworks.com/discovery/image-segmentation.html): code samples and how-tos.
* [ImageJ Trainable Weka Segmentation](http://imagej.net/Trainable_Weka_Segmentation): Neural network trainable image segmentation
* [Point Cloud Library](http://www.pointclouds.org/): PCL has a bunch of tools to deal with 3D point cloud data and might be used to match or segment objects.

_**Check out [Online Resources and Data Sets](https://github.com/amnh/HackTheDeep/wiki/Online-Resources-And-Data-Sets) for more general purpose software and utilities.**_

---

> #### Challenge owner: [Melanie Hopkins](https://github.com/amnh/HackTheDeep/wiki/Melanie-Hopkins)