> #### Use Computer Vision and Machine Learning to Discover and Segment Chondrules in Meteorites

## Background

Computed tomography (CT) is valuable in yielding interpretable tiff stacks of 3D density structure (x-ray attenuation/voxel, 16-bit) of ~1cc samples of meteorite. For example, the stack here would be a target for segmentation (I now have better tiff renderings of this raw data from 2004, which I would point to in the final description):
http://research.amnh.org/~debel/meteorites/Semarkona/Sem2wc-ts2-Xtif8/
The chondrules are the round things. This is a grayscale image analysis problem we approached in 2004 (Schoenbeck et al. 2004 abs) for an easier meteorite to segment. Can we segment the round things in Semarkona automatically?

Sub challenge) Find the frame in the tomography - at what point does the flat polished edge of a sample correlate to a frame in the tomography of the rock?

Bubbles (chondrules) in a rock often join together as “dumbells” (Blob3D, UT Austin, Denton has source code)

round things are "chondrules" - how would you recognize it with computer vision/ML
crystals in a glass - a glass bead

![](https://github.com/amnh/HackTheDeep/blob/master/images/protists.png)
_**Some images of marine protists as seen under an optical microscope**_

---

## Solutions

![](https://github.com/amnh/HackTheDeep/blob/master/images/3D.png)
_**A 3D model showing nucleus (blue), mitochondrion (purple), and multicolored microtubules**_

Above is an example of the final product we hope to achieve (in this case, entirely adjusted manually). We would like to see solutions that automate some of the manual efforts and make it easier for us to produce a model like this. Streamlining any stages of the process, or in an ideal world, combining a number of these automations together into a single tool, would solve the challenge.

Sub-challenge: Find the frame that maps to the mineral map

Some needed solutions include:

* **Selecting candidate cells**. As of now, the TIFF images captured by the TEM are first checked by human eye, then candidate specimens are selected for further adjustment. Is it possible to choose candidate specimens using computer vision?

* **Aligning slices**. Register the orientation of the slices so that changing shapes line up. What do we focus on? The contour of the membrane of the organism; other cells around the organism can be helpful as well. Can you utilize an existing tool or create a new tool that accomplishes this?

* **Correcting distortions**. Specimens from the Museum's transmission electron microscope (TEM) are cut very thinly, and distort in the process. Once slices are aligned with one another, they may need to be adjusted to compensate for nonlinear compression, skew, and other distortions. This could also include image adjustment of contrast and brightness; slices can also have oil spots, staining artifacts, dust, oil, or other image artifacts to clean up.

* **An Illustrator 3 replacement**. Build a tool that will allow the user to create a layer that contains each image and trace the contours and positions of microtubules and membranes as vector shapes. Using known dimensions of depth of layer and length and width of specimen, we can create 3D "building blocks" of tubule structures. We would then want an export of the reconstruction of tubules and membranes as a Maya ASCII file.

* **Create a "save file"**. If it is possible to create a unified tool that contains automations for the process, we also want a save file for the entire process. This would be a new file format that contains the layers, vectors, and other metadata (like a PSD file) so that the process can be returned to later to add additional missing tubes or make other fixes.

* **Maya automation**. Once the vector drawings from the 2D images are combined into a model, the outlines of smooth structures are invariably highly erratic, and need to be "cleaned up" - imagine it as a bunch of kinks in a long cord. We need an automated way to smooth out the cord and iron out the kinks without making it completely straight.

![](https://github.com/amnh/HackTheDeep/blob/master/images/protist_anim.gif)
_**Animation made from six cross-section TIFF images. The images have been rotated to match one another, but the different distortions in each image are apparent.**_

---

## Resources
_**Be sure to check the [Online Resources and Data Sets page](https://github.com/amnh/HackTheDeep/wiki/Online-Resources-And-Data-Sets) to see if there might be any general purpose code or utilities you might use, especially for computer vision and image processing.**_

* [Challenge repository files](https://github.com/amnh/HackTheDeep/tree/master/challenges/Iron_Out_the_Kinks): A few publicly available files (unprocessed images, processed images, Adobe Illustrator files, and Maya ASCII files) for one of the protists is available in this repository.
* Additional images and files are available for two other protists are available on a hard drive. Teams that wish to work on this challenge can ask hackathon organizers for access to the hard drive to copy files locally.

_**Please note: because some of the files for this challenge are not yet published we ask that you not keep the files listed as "under NDA" on the hard drive after the hackathon is over. As with all challenges, there will be opportunities for those interested in continuing to work on their projects after the hackathon! **_

**2D image processing:**
* [ImageJ2](http://imagej.net/ImageJ2): The lab is currently experimenting with ImageJ to try and do some of the pre-processing of the 2D TEM images, including automated alignment/registration of each cell.
* [FIJI - Fiji Is Just ImageJ](http://fiji.sc/): This version of ImageJ may be easier to get started with, but may also not have the same capabilities as the full toolkit.
* [CellProfiler](http://cellprofiler.org/): This toolkit may have some capabilities of identifying structures within cells or otherwise contributing to 2D image processing.

**3D image manipulation:**
* [Point Cloud Library](http://www.pointclouds.org/): PCL has a bunch of tools to deal with 3D point cloud data and might be used to match or segment objects. See: http://docs.pointclouds.org/trunk/group__registration.html

**Maya:**
* [Maya scripting documentation](https://knowledge.autodesk.com/support/maya/learn-explore/caas/CloudHelp/cloudhelp/2016/ENU/Maya/files/GUID-1C6C0BC0-002C-4035-ADC7-97AD2F390190-htm.html): Official documentation that explains Maya MEL scripting language and how to use Python in Maya scripting
* [SimplyMaya scripts](https://simplymaya.com/autodesk-maya-resource/mel-scripts/rid/4/page/0/): Example MEL scripts from SimplyMaya

---

> #### Challenge owner: [**Denton Ebel**](https://github.com/amnh/HackTheSolarSystem/wiki/Denton-Ebel)