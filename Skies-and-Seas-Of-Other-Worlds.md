> #### Design software to identify the fate and transport of an oil patch in the surfzone using drone imagery

### Hackathon Findings

## Hackathon Projects

* [Paint The Ocean](https://github.com/HackTheDeep/paint-the-ocean) by [Newmans](https://github.com/orgs/HackTheDeep/teams/newmans) and their [presentation](https://github.com/amnh/HackTheDeep/blob/master/presentations/7%20Newmans.key)

## Background

Unmanned aerial vehicles (UAVs) are relatively small, remotely operated aircraft that are becoming increasingly
popular as environmental surveying platforms. Their ability to fly in any direction greatly simplifies launching and landing procedures, making them an ideal instrument for monitoring otherwise difficult-to access and highly dynamic areas, in particular surfzones (Brouwer et al 2014).

The Surfzone Coastal Oil Pathways Experiment examined the surfzone control on oil transport on a sandy, rip channeled beach with a crescentic outer bar system was performed on Fort Walton Beach, Florida, in December 2013. Several done missions were flown with varying Rhodamine water tracing dye releases to measure the spread of the dye along the coast. 

![](https://github.com/amnh/HackTheDeep/blob/master/images/img-1200.JPG)

_**Evolution of a dye cloud over a domain of (O)(100 x 100 m). Photo credit to Dr. Reniers and Dr Brouwer**_

One of the fundamental and unresolved questions in surfzone dynamics is how to predict the transport (spread + advection) of a patch of oil along the coast. The overarching goal here is to use machine learning and data mining approaches (eg artificial neural networks) to predict dispersion (spread) and advection estimates of pollutants in the surfzone.

---

## Solutions


1. * _**A "deep dream" oil spill generator.**_ Can we train a deep learning neural network using drone imagery to predict transport of oil spills? 

* _**Anything else you can think of!**_

---

## Resources

* [Resource link](http://hackthedinos.github.io/RC-pangea3/public/): A resource

---

> #### Challenge owner: [David Lindo](https://github.com/amnh/HackTheDeep/wiki/David-Lindo)
> #### Create Animations and Interactive Tools to Understand the Motion of Sailing Objects in the Vicinity of a Hurricane

* [Deep Bloo](https://github.com/HackTheDeep/eye-of-maria-DeepBlue) by [Bluecadet](https://github.com/orgs/HackTheDeep/teams/bluecadet) and their [presentation](https://github.com/amnh/HackTheDeep/blob/master/presentations/2%20DeepBloo.key)

* [Hurricane Cousteau](https://github.com/HackTheDeep/Hurricane-Cousteau) by [Cousteau](https://github.com/orgs/HackTheDeep/teams/cousteau) and their [presentation](https://github.com/amnh/HackTheDeep/blob/master/presentations/3%20HurricaneCousteau.key)

* [Team C Eye of Maria](https://github.com/HackTheDeep/the-eye-of-maria) by [Team C](https://github.com/orgs/HackTheDeep/teams/team-c) and their [presentation](https://github.com/amnh/HackTheDeep/blob/master/presentations/1%20TheEyeOfMaria.key)

## Background

There is no meteorological event that exposes the power of nature to unleash more devastation than a hurricane. This has been evident this year as hurricane Maria have battered, from east to west, Dominica, Guadeloupe, the United States Virgin Islands, Puerto Rico, the Dominican Republic, and Haiti. A question that has not received particular attention in the aftermath of Maria is what is the damage of the hurricane as it crosses the ocean? For example, what is the fate of sailing, drifting and floating objects that came across the track of Hurricane Maria?

![](https://github.com/amnh/HackTheDeep/blob/master/images/GOES_satellite_fast_lighter.gif)

_**Animation of NOAA's GOES satellite imagery showing Hurricane Maria. Video credit to NASA.**_

It is scientifically and computationally challenging to generate understanding of the potential effects of Hurricanes on land. These endeavors are even more challenging because of the scarcity of observations in the ocean. Nevertheless, considerable opportunities for making progress is provided by advances in computational visualization techniques (participant's expertise) together with an explosion in ocean observational data available from drifters and floats. We will use two datasets: 

1) Data collected by ocean drifters during the period 2017/08/27-2017/10/16 - 20 days before, during, and 20 days after Hurricane Maria - for the region 10-37N and 50-90W. Ocean drifters are the high-tech version of the "message in a bottle". They consist of a surface buoy and a subsurface drogue (anchor), attached by a long, thin tether. The buoy measures sea surface temperature and location (longitude and latitude) data of the drifter, and has a transmitter to send the data to passing satellites. 

![](https://github.com/amnh/HackTheDeep/blob/master/images/drifter_lower.gif)

_**Surface and subsea deployment of a drifter. Video credit to Dr. Buston and Dr. Lindo-Atichati.**_

2) Data collected by ocean floats during the period 2017/08/27-2017/10/16 - 20 days before, during, and 20 days after Hurricane Maria - for the region 10-37N and 50-90W. Ocean floats are, counter intuitively, devices that sink. They are free-drifting profiling devices that measure the temperature and salinity of the upper 2000 m of the ocean, and also record their positions. They spend most of their life drifting at depth where they are stabilised by being neutrally buoyant at the "parking depth". At typically 10-day intervals, the floats pump fluid into an external bladder and rise to the surface over about 6 hours while measuring temperature and salinity. Satellites or GPS determine the position of the floats when they surface, and the floats transmit their data to passing satellites

![](https://github.com/amnh/HackTheDeep/blob/master/images/argo.gif)

_**Surface and subsea deployment of an Argo float. Video credit to Dr. Lindo-Atichati, NOAA/AOML, and the Argo Project.**_

The rapid mobilization of scientific and computing capacity will enable this untested but potentially transformative work on the motion of sailing objects in the vicinity of hurricanes. It is expected that the computing skills of participants will significantly contribute to advance this exploratory work.

---

## Solutions

Hurricane simulators. For example:
 
1. Recreate dispersion of real sailing objects during Hurricane Maria
2. Simulate dispersion of thousands of virtual sailing objects on the track of a hurricane. That would enable different hurricane categories and hurricane tracks.

Anything you can think of!

---

## Resources
For Solution 1.
* Drifters' geospatial data collected in the region during Maria: Dr Lindo-Atichati will share a Dropbox link on Slack
* Floats' geospatial data collected in the region during Maria: Dr Lindo-Atichati will share a Dropbox link on Slack

For Solution 2.
* [Modeled Ocean Currents](http://tds.hycom.org/thredds/GLBu0.08/expt_91.2.html?dataset=GLBu0.08-expt_91.2-uv3z): Gridded eastward velocity (u) and northward velocity (v) data from HYCOM experiment GLBu0.08
* [Tracking model of virtual ocean particles](https://github.com/OceanParcels/parcels): PARCELS: Probably A Really Computationally Efficient Lagrangian Simulator


---

> #### Challenge owner: [David Lindo](https://github.com/amnh/HackTheDeep/wiki/David-Lindo)