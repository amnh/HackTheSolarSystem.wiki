> #### Experiment with Multi-User Mixed Reality Experiences to Educate Others About the Solar System

## Hackathon Findings

* tk

## Hackathon Projects

* [M R Solar System](https://github.com/HackTheSolarSystem/m-r-solar-system) and its [presentation](https://github.com/amnh/HackTheSolarSystem/blob/master/presentations/16_meteorite-mineral-mapping.pptx)
* [Be A Star](https://github.com/HackTheSolarSystem/beAStar-front), [backend repo](https://github.com/HackTheSolarSystem/beAStar-back) and its [presentation](https://github.com/amnh/HackTheSolarSystem/blob/master/presentations/18_Lapis.pptx)
* [Space Mobile](https://github.com/HackTheSolarSystem/SpaceMobile) and its [presentation](https://github.com/amnh/HackTheSolarSystem/blob/master/presentations/17_MineralMapping.pptx)
* [Solar System VR-ified](https://github.com/HackTheSolarSystem/solar-system-vrified) and its [presentation](https://github.com/amnh/HackTheSolarSystem/blob/master/presentations/16_meteorite-mineral-mapping.pptx)
* [Mixed Reality Flatiron](https://github.com/HackTheSolarSystem/MixedRealityFlatIron) and its [presentation](https://github.com/amnh/HackTheSolarSystem/blob/master/presentations/18_Lapis.pptx)
* [Humane Spice Import](https://github.com/HackTheSolarSystem/humane-spice-import) and its [presentation](https://github.com/amnh/HackTheSolarSystem/blob/master/presentations/11_Humane%20SPICE%20Import.pptx)

## Background

The Science Visualization Group at AMNH (SVG - formerly known as Science Bulletins) is responsible for the production of a great deal of content for education, outreach, and science communication (including podcasts, graphics, interactives, videos, and space shows played in the Hayden Planetarium and around the world); for the administration of various programs and grants related to science visualization (including the [OpenSpace](https://www.openspaceproject.com/) project); and also for the exploration of new tools and technologies to improve and enhance exhibits or other Museum visitor experiences.

SVG is collaborating with educators from the Museum's Education department on this challenge in order to explore the implementation of so-called "mixed reality" experiences. As the toolkits for virtual and augmented reality has been developing, museums and institutions of all kinds have been experimenting with these burgeoning technologies to see what advantages and disadvantages they confer. Museums especially have their own unique constraints, as they must strike a balance between providing a captivating user experience and communicating vital information - all while maintaining scientific accuracy!

![](https://github.com/amnh/HackTheSolarSystem/blob/master/images/Augmented-reality.jpg)
_**An example of multi-user mixed reality.**_

Mixed reality prototypes and other types of interactive projects are being made at the Museum, but SVG would like to see what ideas your team has when it comes to creating multi-user interactive experiences and suggesting how they would be used in an educational capacity. One consideration that immediately comes to mind is **peer learning** - it has been shown that learning and sharing information with peers is a great way to attain educational goals, especially among younger students. A multi-user mixed reality experience could enable peer learning by giving the users different pieces of information that they have to communicate to others and require all users to work together to achieve goals.

### What Should We Teach Others About The Solar System?

When educators approach the topic of the solar system, they traditionally focus on comparison and contrast of the various characteristics of the objects residing in it, and on comprehension of the scale of objects or their distances in relation to each other. As an example, when comparing the various planets in the solar system, educators often compare and contrast:

* planetary landscapes and surface features
* planetary core features
* planetary atmospheres (if a planet has one!)

Educators also need to make use of context and points of reference, especially in terms of comparing issues of scale and distance. For example, they could try to compare the size of Olympus Mons (the biggest volcano in Solar System) to the size of Mt. Hood (an Earth volcano) - but what other object or point of reference could they use to truly comprehend the differences in scale?

![](https://github.com/amnh/HackTheSolarSystem/blob/master/images/1415963337829_wps_2_Graphic_Shows_The_Size_Of.jpg)
_**This image combines a photograph of Los Angeles with comet 67P Churyumov-Gerasimenko (the comet is around 3.5 km by 4 km).**_

---

## Solutions

SVG has a model of the solar system in Unity that could be used in your solution. You are free to work with whatever libraries or technologies you like to create your prototype experience, keeping in mind that the most key aspect is that _**it must be a multi-user experience in some way**_. We are primarily looking for solutions based on interaction between multiple mobile devices, like smartphones. Consider: how will bluetooth figure in? There are a vast array of bluetooth beacons all around the Museum, mostly used by the AMNH Explorer app for location detection. What about geolocation generally, how could that be a part of this experience?

You may find some resources or projects from the first AMNH hackathon, [Hack The Universe](https://github.com/amnh/HackTheUniverse/wiki), to be useful. Here are a few challenges of interest - you can find past projects linked at each page below:
* [Solar System Scale](https://github.com/amnh/HackTheUniverse/wiki/Solar-System-Scale)
* [Cosmic Weight Loss](https://github.com/amnh/HackTheUniverse/wiki/Cosmic-Weight-Loss)
* [Build a Working Solar System](https://github.com/amnh/HackTheUniverse/wiki/Build-a-Working-Solar-System)
* [Hall of the Universe Tour](https://github.com/amnh/HackTheUniverse/wiki/Hall-of-the-Universe-Tour)

Some possible solutions might be:

* _**"Angry birds" in the solar system.**_ Can you create some kind of "gravity assist" interactive experience where multiple users have to work together towards a particular goal? Something like a mission simulation where you have to launch a craft and use gravitational fields to get to a certain location? What if different users could act as different systems or instruments on the spacecraft, receiving different information they have to share with each other?

* _**Viewing different wavelengths of light.**_ Our eyes aren't that great! What if we could "see" solar system objects differently, the way that instruments on spacecraft do? Kind of like those examples of how a bee sees a flower differently that humans do? What if one user could wave a mobile device in front of an object and see it one way, and another user could see it a totally different way?

* _**SUB-CHALLENGE: SPICE converter for Unity**_ - NASA uses a file format called SPICE to store data about the telemetry of spacecraft; with SPICE data, you can determine a very precise position and orientation of a spacecraft in space and time, even down to the positioning of all of its instruments at particular times. This allows us to create visualizations of past, present, and future space missions! OpenSpace uses portions of SPICE files for its visualization, but as far as we know there is no such tool to do the same thing in an engine like Unity. This would be a super valuable tool for the Museum but also for anyone else who wants to do any kind of space modeling or scientific visualization in Unity or other similar game engines. It could also be useful for you to create a new kind of file format, as there are past missions which don't have SPICE data (like old Apollo missions) that we want to visualize. You may want to consider making something like a JSON style file format or some such for the relevant portions of SPICE files needed for mission visualization.

* _**Anything else you can think of!**_

---

## Resources

* [SVG's Solar System Unity model](https://www.dropbox.com/s/ip2f55r794y9n03/DigitalUniverse_SolarSystem.unitypackage?dl=0): A Dropbox link to our solar system model in Unity. It's a single .unitypackage file that you can download and open to import into any version of Unity. Contact a hackathon organizer or ask in the Slack channel if you need any help with it!

* [AR-Kit docs](https://developer.apple.com/arkit/): Apple's AR-Kit.

* [twilio Programmable Video API](https://www.twilio.com/video): Can be used for real-time, multi-user audio and video communications to any web or mobile application.

* [What is NAIF SPICE?](https://naif.jpl.nasa.gov/naif/spiceconcept.html): Background on SPICE kernels.

* [SPICE overview slides](https://naif.jpl.nasa.gov/pub/naif/toolkit_docs/Tutorials/pdf/individual_docs/03_spice_overview.pdf)

* [SPICE tutorials](https://naif.jpl.nasa.gov/naif/tutorials.html)

* [NGSS HS Space Systems standards](https://www.nextgenscience.org/topic-arrangement/hsspace-systems): Educational resource - NGSS practices, core ideas, and crosscutting concepts for space systems.

* [NASA Solar System Exploration site](https://solarsystem.nasa.gov/): Information about current and past investigations of our solar system.

---

> #### Challenge owner: [**Nick Bartzokas**](https://github.com/amnh/HackTheSolarSystem/wiki/Nick-Bartzokas) and [**Yvonne De La Pena**](https://github.com/amnh/HackTheSolarSystem/wiki/Yvonne-De-La-Pena)